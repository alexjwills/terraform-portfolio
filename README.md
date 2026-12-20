# terraform-portfolio

AWS IAM in Terraform: attribute-based access control with one shared policy, a permission boundary, and three organisation-level patterns written but not deployed.

I'd built these by hand in the AWS console first, then wrote them as code here. The `project-1.x` folders are the Terraform basics I learned along the way, and `project-2.x` is the IAM work. Built in September 2026 with Terraform 1.16 and the AWS provider 5.x.

## What's here

| Folder | What it builds |
| --- | --- |
| `project-1.1` to `project-1.7` | Terraform basics: plan and apply, variables and outputs, references between resources, an S3 state backend with DynamoDB locking, a first module, and workspaces |
| `project-2.1` | Three department roles from one module, sharing one ABAC policy |
| `project-2.2` | A user with `PowerUserAccess`, capped by a permission boundary |
| `project-2.3` | A service control policy, a cross-account role and an Identity Center permission set, written but not applied |
| `project-2.4` | 2.1 and 2.2 together, applied and destroyed as one |
| `project-2.5` | ECR, the ECS roles and the task definition for [abac-ecs-fargate](https://github.com/alexjwills/abac-ecs-fargate) |

## ABAC

`ABAC-Engineering-Role-tf`, `ABAC-Finance-Role-tf` and `ABAC-Marketing-Role-tf` come from one module, `modules/abac-role/`, each tagged with its department. They share one policy, which allows `s3:GetObject` when `aws:PrincipalTag/department` matches `s3:ExistingObjectTag/department`. The policy never names a department, and adding one is another module call.

## Permission boundary

`delegated-power-user-tf` has `PowerUserAccess`, with `PowerUserBoundary-tf` as its boundary. The boundary allows `s3:Get*`, `s3:List*`, `iam:Get*` and `iam:List*`. A user's effective access is what both allow. This one can read but not create. When I tested the console version, `s3:CreateBucket` was refused and reads worked. Here I checked the boundary was attached with `aws iam get-user --query 'User.PermissionsBoundary'`.

I made it a user, where everything else here is a role. With no role to assume, the boundary is the only thing being tested.

## Not deployed

`project-2.3` passes `terraform validate` and `plan`, but all three resources need an AWS Organization, which my single account doesn't have:

- an SCP denying actions by the root user across the account
- a role trusted by a different account
- a read-only Identity Center permission set

Applying the SCP would fail with `AWSOrganizationsNotInUseException`.

## Things I learned the hard way

- `validate` and `plan` don't check policy JSON. A `Principle` typo for `Principal` passed both and would only have failed at apply.
- `s3:ListBucket` needs the bucket ARN, not `bucket/*`. Giving it the object ARN denied listing completely.
- `project-1.4` builds its own state bucket and lock table. I reproduced a lock conflict there. Destroying the backend failed partway, and I finished the clean-up with the AWS CLI.

## Decisions

- New resources with a `-tf` suffix, alongside the console versions. Importing them would have meant matching every attribute exactly, and could have changed resources I was still using.
- Roles trust `arn:aws:iam::<account_id>:root`. That doesn't give root's permissions. It lets the account decide, through IAM policy, who can assume the role.
- The account ID and bucket name are variables with no default, supplied with `-var` or a `.tfvars` file, which is in `.gitignore`.

## Usage

```bash
cd project-2.4
terraform init
terraform plan -var="account_id=<your account ID>" -var="bucket_name=<your bucket>" -out=tfplan
terraform apply tfplan
terraform destroy -var="account_id=<your account ID>" -var="bucket_name=<your bucket>"
```

The provider uses an AWS CLI profile called `portfolio`. State is local, apart from `project-1.4`.

## Known limitations

- `project-2.3` has never been applied.
- `ListBucket` isn't limited by department.
- No pipeline. Everything was planned and applied by hand.
