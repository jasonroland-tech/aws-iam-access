# Lab guide: AWS access with IAM, plus Python basics

**Scenario:** Lakeview Health staff share one AWS login, and servers use access keys saved in files. The team wants named users, roles for servers, tight permissions and MFA.

**Two parts, about 60 and 45 minutes.**
**Cost: about 2 cents an hour** while the test server runs in step 5. IAM and Python are free.

📸 = screenshot for the README. Redact account IDs and bucket names.

## Before you start

- [ ] A practice AWS account and a sign in that can manage IAM, S3 and EC2. Don't use the root user.
- [ ] An authenticator app on your phone.
- [ ] Python 3. Check with `python3 --version`.
- [ ] Clone this repo into your labs folder.

## Part 1: Access in AWS (60 min)

**1. Create a user.** IAM console > **Users** > **Create user**:
- Name: `jason-dev`. Console access: on
- Attach `AmazonS3ReadOnlyAccess`

📸 the review page. Never screenshot the password.

*Why:* One person, one user. Then every action has a name on it.

**2. Create a group.** **User groups** > **Create group**. Name it `Admins`, add `jason-dev`, attach `AmazonEC2FullAccess`. 📸

*Why:* You manage the group, not each person.

**3. Create a bucket.** S3 console > **Create bucket**. Choose a unique name and leave **Block all public access** on. Upload `python/step1.py`.

**4. Create a role for servers.** **Roles** > **Create role** > **AWS service** > **EC2**. Attach `AmazonS3ReadOnlyAccess`. Name it `ec2-s3-read-role`. 📸

*Why:* Choosing EC2 means only EC2 servers can use this role.

**5. Test it from a server.** Launch an Amazon Linux `t3.micro` named `iam-role-lab`. Under **Advanced details**, set the **IAM instance profile** to `ec2-s3-read-role`. Connect to it and run:
```bash
aws s3 ls
aws s3 ls s3://YOUR-BUCKET-NAME
```
Expect the bucket, then `step1.py`. 📸

*Why:* You never ran `aws configure`. The role gave the server temporary credentials.

**6. Terminate `iam-role-lab`.**

**7. Create a custom policy.** **Policies** > **Create policy** > **JSON**. Paste [`policies/bucket-read-only.json`](policies/bucket-read-only.json) and put your bucket name in both places. Name it `jason-bucket-read-only` and attach it to `jason-dev`. 📸

| Line | Why |
| --- | --- |
| `s3:ListBucket` on the bucket | See the file names |
| `s3:GetObject` on `bucket/*` | Open the files |

**8. Remove the broad policy (not done in the lab run).** Detach `AmazonS3ReadOnlyAccess` from `jason-dev`.

*Why:* Permissions add up. While the broad policy is attached, the user can still read every bucket.

**9. Turn on MFA.** **Users** > `jason-dev` > **Security credentials** > **Assign MFA device** > **Authenticator app**. Scan the code and type two codes in a row. 📸 the result, never the QR code.

**10. Test as the user (not done in the lab run).** Sign in as `jason-dev` in a private window. Your bucket should open by its direct link. Another bucket should say access denied. 📸

**11. Clean up.** Empty and delete the bucket. Delete the custom policy, the role, the group and the user.

## Part 2: Python basics (45 min)

**12. Run each script and read it first.**
```bash
cd python
python3 step1.py
```

| File | Teaches | Expect |
| --- | --- | --- |
| `step1.py` | Print text | Two lines |
| `step2.py` | Variables: named boxes for values | `Jason 30 True` |
| `step3.py` | A list and a dictionary | One line each |
| `step4.py` | `if`, `elif`, `else` | `Positive`, `Negative` or `Zero` |
| `step5.py` | `for` and `while` loops | Letters, then 1 to 5 |
| `step6.py` | A function that returns a value | `8` |
| `main.py` | Using code from another file | `Hello, Jason` |

📸 each run.

*Why:* A policy decides who can do something. Scripts are how you check that for hundreds of users. The same `if` and loop you see here are what an access report uses.
