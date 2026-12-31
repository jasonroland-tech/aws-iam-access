# Lakeview AWS Access: Users, Groups, Roles, Custom Policy and MFA

> **Loom walkthrough:** _link coming soon_ · **Status:** built and tested

**AWS Lab 6 of the Lakeview Health cloud engineering series.**

Lakeview Health staff share one AWS login, and servers use access keys saved in files. Nobody can say who did what. This lab gives each person their own user, gives servers a role instead of keys, limits one bucket with a custom policy, and turns on MFA. A short Python section covers the scripting basics behind access automation.

## What this proves

| Skill | Evidence |
| --- | --- |
| User and group access | A named user, with permissions coming from a group ([screenshot 02a](screenshots/02a-group-member.png)) |
| Roles instead of keys | A server reads S3 with no access keys on it ([screenshot 04](screenshots/04-s3-without-keys.png)) |
| Least privilege | A custom policy for one bucket and two actions ([`bucket-read-only.json`](policies/bucket-read-only.json)) |
| MFA | A virtual MFA device on the user ([screenshot 06](screenshots/06-mfa-on.png)) |
| Access review | Found that a broad policy makes the narrow one pointless. See What I learned |
| Python basics | Variables, conditions, loops, functions and modules ([`python/`](python)) |

## Design

```
People                               Servers
jason-dev (password + MFA)           EC2: iam-role-lab
   │                                    │
   ├── group Admins                     └── role ec2-s3-read-role
   │     └── AmazonEC2FullAccess              └── AmazonS3ReadOnlyAccess
   ├── AmazonS3ReadOnlyAccess                       │
   └── jason-bucket-read-only                       ▼
         (one bucket, list and read)          S3 bucket: step1.py
```

People get a **user and MFA**. Servers get a **role**. Neither one needs a saved access key.

## Decisions and trade-offs

| Chose | Instead of | Why | Production would |
| --- | --- | --- | --- |
| A role on the server | Access keys in a file | Role credentials are temporary and AWS rotates them | Do the same, limited to one bucket |
| Permissions through a group | Attaching to each user | Change the group once and everyone gets it | Use groups in Identity Center, as in [Lab 1](https://github.com/jasonroland-tech/aws-landing-zone) |
| A custom policy for one bucket | The managed S3 read policy | The managed policy opens every bucket | Use the custom policy **and remove the managed one** |
| `AmazonEC2FullAccess` for the group | Only the actions needed | It matched the lab | Limit by action, region and tag, and don't call a group Admins if it isn't |
| An IAM user with a password | Single sign on | Teaches how IAM works underneath | Use Identity Center with Okta, so there are no IAM users for people |
| Turning MFA on for one user | Requiring it with a policy | One user in the lab | Deny actions without MFA, for everyone |

## Results

| Test | Expected | Result |
| --- | --- | --- |
| Set up a named user | S3 read access only | ✅ `jason-dev` with `AmazonS3ReadOnlyAccess` (01) |
| Give access through a group | User inherits it | ✅ `AmazonEC2FullAccess` shows as attached via `Admins` (02, 02a, 05) |
| Create a role for EC2 | Role with S3 read access | ✅ `ec2-s3-read-role` created (03) |
| List S3 from the server | Bucket and file listed | ✅ `aws s3 ls` shows both (04) |
| Attach the custom policy | Listed as customer managed | ✅ `jason-bucket-read-only` attached (05) |
| Turn on MFA | Enabled with MFA | ✅ Changed from "Enabled without MFA" (05, 06, 06a) |
| Python scripts run | Expected output | ✅ All seven steps (07 to 13) |

**Not captured:** signing in as `jason-dev`. That means the custom policy is attached but was not tested, including that it blocks other buckets. The cleanup has no screenshots.

## Screenshots

Redacted: account ID, bucket name and host names.

| # | Shows |
| --- | --- |
| 01 | User settings before creation |
| 02, 02a | Group permission and group member |
| 03 | Role for EC2 |
| 04 | S3 listed from the server |
| 05 | All three policies on the user, before MFA |
| 06, 06a | MFA on, and the device |
| 07 to 09 | Python: print, variables, lists and dictionaries |
| 10, 11 | Python: conditions and loops |
| 12, 13 | Python: a function, then a module |

## What I learned

- **Permissions add up.** `jason-dev` has the narrow bucket policy and also the broad S3 read policy. AWS allows an action if any policy allows it, so this user can still read every bucket. Least privilege means **removing** access too.
- **Listing and reading are separate.** `s3:ListBucket` applies to the bucket. `s3:GetObject` applies to the files, so it needs `/*` on the end. Mix them up and one of them fails.
- **A role beats a key.** The server listed S3 with nothing saved on it. There is no key to leak, rotate or forget.
- **`python: command not found` was not a broken script.** My Mac calls it `python3`.
- **A module is a file you can reuse.** `main.py` borrows `greet` from `mymodule.py`, so the code lives in one place.

## Explain it three ways

- **To engineers:** An IAM user gets EC2 access from a group and bucket scoped S3 access from a customer managed policy. An EC2 instance profile gives S3 read access through temporary role credentials.
- **To managers:** Each person has their own login, so actions can be traced. When someone changes jobs, you change their group instead of hunting for permissions.
- **To executives:** No shared passwords and no keys left in files, which are common causes of cloud breaches. It also makes audits simpler, because access is tied to a person.

## Engineering standards

- **Every push:** the policy file is checked for valid JSON and wildcards, and every Python script is run and its output compared, and a Trivy scan for misconfigurations and committed secrets, published to the repo's Security tab.
- **Changes go through pull requests** with a template (what and why, testing, risk and rollback, security impact) and a CODEOWNERS file.

## Run it

See [LAB-GUIDE.md](LAB-GUIDE.md). Built on [aws-landing-zone](https://github.com/jasonroland-tech/aws-landing-zone).

---

## Lakeview Health cloud engineering series

| # | Project | Focus |
| --- | --- | --- |
| 1 | [aws-landing-zone](https://github.com/jasonroland-tech/aws-landing-zone) | Organizations, SCPs, org CloudTrail, Okta sign in |
| 2 | [aws-app-platform](https://github.com/jasonroland-tech/aws-app-platform) | VPC, ECS Fargate, ALB with WAF, Multi AZ RDS |
| 3 | [aws-terraform-ansible](https://github.com/jasonroland-tech/aws-terraform-ansible) | Terraform modules, EC2, S3, Ansible, nginx |
| 4 | [aws-container-cicd](https://github.com/jasonroland-tech/aws-container-cicd) | Docker, Jenkins pipeline, Kubernetes manifests |
| 5 | [aws-vpc-mysql](https://github.com/jasonroland-tech/aws-vpc-mysql) | VPC, public and private subnets, Linux, MySQL |
| 6 | **aws-iam-access** (this repo) | IAM users, groups, roles, custom policy, MFA |

Identity and access management labs: see the [identity lab series](https://github.com/jasonroland-tech/active-directory-lab#lakeview-health-identity-lab-series).
