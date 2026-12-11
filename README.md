<p align="center"><img src="assets/banner.svg" alt="Terraform: Two Engineers, One State" width="100%"></p>

| | |
|-|-|
| **Time** | 75-90 min |
| **Cost** | free (S3 pennies) |
| **You need** | An AWS administrator user (the IAM lab), the AWS CLI v2, Terraform 1.10 or newer, git and a terminal |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** Terraform remembers what it built in a file called the *state*, which by default sits on one person's laptop. You move it to a shared, locked place in S3, watch the lock stop a second person, and undo a bad change.

| You start with | You finish with |
|----------------|-----------------|
| a small Terraform project (three settings) whose state is on your disk | the state in a versioned, encrypted S3 bucket with locking, a bad apply rolled back, and a clean teardown |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=3f8c807e" width="300" alt="Ines holds the state lock while her apply waits; Marco gets a lock error, then runs once the lock is released"></p>

Today you pair with Inês, a senior engineer. Last Thursday, Inês and Marco both ran `terraform apply` from their own laptops, each with their own state file, and overwrote each other's work without noticing. *"Let's make sure it can never happen again. I'll ask questions, you drive."*

> [!IMPORTANT]
> **Your mission**
> - Create a **state bucket** that is versioned, encrypted and private
> - Move the state into it with an **S3 backend** that uses **native locking**
> - Watch the lock stop a second `apply`, and read the lock file in S3
> - Survive a **bad apply**: find the previous state version, restore it, and let Terraform repair the real world
> - Prove it, then tear it down

**Time:** 75-90 min | **Cost:** free (S3 pennies) | **You need:** an AWS administrator user (the IAM lab), the AWS CLI v2, Terraform 1.10 or newer, git and a terminal

> [!NOTE]
> **Note** You share one AWS account with your whole class. Everything this lab creates carries your **handle** (your IAM user name in lowercase; `.lab/handle.sh` prints it) in its name or in a `student` tag, and the checks and the teardown only look at yours. The provided `data "external"` block in `terraform/main.tf` reads it for you.


<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **state** | the file where Terraform remembers what it built |
| **backend** | where the state is kept: on your disk by default, or in S3 so the whole team shares it |
| **lock** | a marker that says "somebody is applying right now", so two people cannot change the state at once |
| **versioning** | S3 keeps every older copy of a file, so a bad write can be undone |
| **force-unlock** | removes a lock that was left behind. Dangerous if the other person is really still working |
| **`-chdir=terraform`** | runs the command as if you were inside the `terraform/` folder, so you do not need `cd` |
| **`init`** | prepares the folder: downloads the providers and connects the backend. Run it first, and again after changing the backend |
| **`plan`** | shows what Terraform would change. It changes nothing |
| **`apply`** | makes the changes. It shows the plan and waits for you to type `yes` |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Warm-up: the state on your own disk

Fork this repository and clone your fork. The Terraform code is in `terraform/`. Run:

```bash
terraform -chdir=terraform init
terraform -chdir=terraform apply
```

`init` prepares the folder (`-chdir=terraform` means "run this as if I were inside `terraform/`"). `apply` shows what it will create and waits: type `yes` to confirm. It creates three parameters under `/clippy/<your handle>/staging/`. Now look at what Terraform wrote next to your code:

```bash
ls -l terraform
python3 -m json.tool terraform/terraform.tfstate | head -40
```

> [!NOTE]
> **Predict** Inês asks: *"If I copy this folder to Marco's laptop and Marco runs `terraform plan`, what does Terraform on that laptop believe exists?"* And if he has no state file at all? Write both answers before you run anything.

> [!NOTE]
> **Think** The `.gitignore` already excludes `*.tfstate*`. Why must a state file never be committed to git, even in a private repository? (Open it and search for the word `value`.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - A safe place for the state

<p align="center"><img src="assets/gifs/recon.gif?v=4ee97bf1" width="640" alt="Terminal recording: the state file Terraform wrote next to the code on the local disk, its JSON header, and the three tracked parameters"></p>

The state needs a home that is shared, **versioned** (so a bad write can be undone), **encrypted** and **private**. Create a bucket named exactly:

```text
clippy-tfstate-<your handle>-<your 12-digit account id>
```

in `us-east-1`. Your **handle** is your IAM user name in lowercase (`.lab/handle.sh` prints it). Your account id comes from `aws sts get-caller-identity --query Account --output text`.

The whole class shares one AWS account, so the handle keeps your bucket and your parameters apart from your classmates'. To get the full name: `echo clippy-tfstate-$(.lab/handle.sh)-$(aws sts get-caller-identity --query Account --output text)`. Do it with the AWS CLI (`aws s3api ...`, use `--help`), and set:

- **versioning** enabled;
- **default encryption** on (SSE-S3 is enough);
- all four **public access block** options on.

<details>
<summary>Show the commands for the bucket</summary>

```bash
B=clippy-tfstate-$(.lab/handle.sh)-$(aws sts get-caller-identity --query Account --output text)
aws s3api create-bucket --bucket $B --region us-east-1
aws s3api put-bucket-versioning --bucket $B --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket $B --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
aws s3api put-public-access-block --bucket $B --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

(In `us-east-1` you must **not** pass a `LocationConstraint`; every other region needs one.)

</details>

> [!NOTE]
> **Think** Inês asks the classic question: *"Why can't Terraform create this bucket in the same configuration that uses it as a backend?"* Answer in your own words. This is the chicken and egg problem of remote state. What are two ways teams solve it?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Move the state

Open `terraform/main.tf` with `nano terraform/main.tf` (`Ctrl+O`, `Enter` saves, `Ctrl+X` closes). The `TODO` marks the place for the backend. Add a `backend "s3"` block with:

- the bucket from Part 1 (**the name must be literal**: backend blocks cannot use variables), and a `key` of your choice, for example `clippy/staging/terraform.tfstate`;
- `region = "us-east-1"` and `encrypt = true`;
- **native locking**: `use_lockfile = true`. (Older guides use a DynamoDB table for this. With Terraform 1.10 or newer you do not need one: the lock is a small object in the same bucket.)

<details>
<summary>Show the shape of the backend block</summary>

It goes inside the `terraform { ... }` block, where the `TODO` is. Replace the bucket name with your own, written out in full:

```hcl
backend "s3" {
  bucket       = "clippy-tfstate-YOURHANDLE-YOURACCOUNTID"
  key          = "clippy/staging/terraform.tfstate"
  region       = "us-east-1"
  encrypt      = true
  use_lockfile = true
}
```

</details>

Then migrate:

```bash
terraform -chdir=terraform fmt
terraform -chdir=terraform init -migrate-state
```

Answer **yes** to copy the state. Check the result:

```bash
aws s3api list-object-versions --bucket clippy-tfstate-<handle>-<account> --query 'Versions[].[Key,VersionId,LastModified]' --output table
terraform -chdir=terraform state list
```

Delete the old local state file, so nobody is tempted to use it: `rm -f terraform/terraform.tfstate terraform/terraform.tfstate.backup`.

> [!TIP]
> **Checkpoint** `terraform state list` still shows three `aws_ssm_parameter.clippy[...]` entries, and the bucket holds one version of your state key. Commit the backend block (and nothing else): `git status` must show no state files.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - The collision

Now reproduce Thursday, safely. Use two terminals in the same folder.

Open a second terminal (on WSL, a second Ubuntu window; on OrbStack, a second `orb` shell; a second tab of your terminal app works too) and go to the lab folder in both.

In **terminal A**, run this and **do not answer** the confirmation prompt (do not type `yes` or `no`). Terraform is holding the lock while it waits for you:

```bash
terraform -chdir=terraform apply -replace='aws_ssm_parameter.clippy["code_length"]'
```

> [!NOTE]
> **Note** `-replace=...` is a tiny, harmless trick: it tells Terraform to rebuild one parameter (same name, same value), just so there is **something to apply**. Your code and AWS already match, so a plain `apply` would say "No changes" and never take the lock. We never confirm it: you will answer `no`, so nothing changes in AWS. The only point is to make Terraform stop at the prompt, holding the lock.

In **terminal B**, run the same command.

> [!NOTE]
> **Predict** What will terminal B say, and how long will it wait? Read the whole error: it names who holds the lock, since when and for which operation.

While A is still waiting, look in S3:

```bash
aws s3 ls s3://clippy-tfstate-<handle>-<account>/ --recursive
```

You will see a second object next to the state, ending in `.tflock`. That object **is** the lock. Now answer `no` in terminal A and watch the lock file disappear.

> [!WARNING]
> **Break it** Run the same apply (with `-replace`) in terminal A again, and this time stop it abruptly (close the terminal window or kill the process). The lock file stays behind and nobody can apply. Run `terraform plan` to see the error and copy the lock **ID**, then release it with `terraform -chdir=terraform force-unlock <ID>`. Why is `force-unlock` dangerous, and what must you be sure of first?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - The bad apply, and the way back

Marco has a new idea: caching for three seconds "will make it faster". In `terraform/main.tf` change `cache_ttl` from `"300"` to `"3"`, run `terraform apply`, and confirm with `aws ssm get-parameter --name /clippy/<your handle>/staging/cache_ttl`. The real world is now wrong, and so is the latest state. Inês asks you to put things back, **starting from the state**.

1. List the versions of the state object (`aws s3api list-object-versions`, as before). Which one is the state from **before** the bad apply?
2. Download that version: `aws s3api get-object --bucket ... --key ... --version-id <id> old.tfstate` (put in the real bucket, key and version id, without the `<` `>`).
3. Upload it as the current version: `aws s3api put-object --bucket ... --key ... --body old.tfstate`. This creates a **new** version, it does not rewrite history. (`old.tfstate` is ignored by git.)

> [!NOTE]
> **Predict** The restored state says `cache_ttl` is 300. The real parameter is still 3. If you now put `"300"` back in `main.tf` and run `terraform plan`, will Terraform report no changes? Decide first, then run it.

Revert the code to `"300"`, run `terraform plan`, read it carefully and then `terraform apply`. Restoring a state file does **not** change the real world: Terraform compares **three** things, the code, the state and the real resources (it refreshes them during the plan), and proposes the change that makes them agree.

> [!NOTE]
> **Think** Putting an object in S3 by hand bypasses Terraform's lock. Under what conditions is that acceptable, and what would a safer procedure look like in a team of ten engineers?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=38b7f543" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 18 of 18 after the state moved to S3, a bad apply and a rollback"></p>

```bash
./verify.sh
```

It checks your code (`fmt`, a literal backend with native locking and encryption, no state or keys committed), the real bucket (versioning, encryption, public access block), the state versions (at least three: the migration, the bad apply and your rollback), that no stale lock is left, and that `terraform plan` finds nothing to change. Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** `terraform init` complains about the backend: the bucket name is wrong, or the handle or the account id in it is not yours. Fewer than three versions: you skipped the bad apply, or the restore did not create a new version. A stale lock: `terraform force-unlock <ID>`, only when nobody is applying. `plan` is not clean: the code says one value, the real parameter another; apply once more.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=2e073f07" width="640" alt="Terminal recording: teardown.sh destroying the parameters and emptying the state bucket, then verify-teardown.sh ending with TEARDOWN VERIFIED 3 of 3"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It destroys the managed parameter, empties the state bucket (every version) and deletes it. Do not delete the bucket first: Terraform needs the state to destroy.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `terraform/` with your `.tf` files (no state, no `.terraform/`)

**Questions to answer**

1. Paste the error of the second `terraform apply` while the first held the lock. What was written in S3 to cause it (`.tflock`), and what do you do if the process holding the lock crashed (`terraform force-unlock`) and what could go wrong?
2. Paste `aws s3api list-object-versions` for your state key. Which version would you restore after a bad apply and how did you do it? What did `terraform plan` say afterwards?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
