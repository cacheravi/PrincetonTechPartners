# Deploy setup (GitHub Actions → S3 + CloudFront)

Pushes to `main` (or a manual "Run workflow") run `.github/workflows/deploy.yml`, which:

1. Gets short-lived AWS credentials through GitHub OIDC (no AWS keys are stored in GitHub).
2. Syncs the repo to the S3 bucket in `S3_BUCKET`, skipping dotfiles/folders (`.git`, `.github`, `.claude`, …) and `*.md` files, and deleting objects that were removed from the repo.
3. Invalidates the CloudFront distribution in `CLOUDFRONT_DISTRIBUTION_ID`.

All targets are GitHub repository variables, so if the bucket or distribution is replaced, only the variables (and the two IAM policy files) need updating. The values below are the ones in use as of December 2026: account `066196453540`, bucket `princetontechnologypartners.com`, distribution `E13UKT5BMSP8OM`. If any of those changed, replace them everywhere in this file and in `.github/aws/*.json` before running the commands.

The one-time setup below needs AWS admin access to account `066196453540` and admin access to the GitHub repo. Run the commands from the repo root with the AWS CLI signed in to that account.

## 0. Check the S3 bucket exists

```sh
aws s3api head-bucket --bucket princetontechnologypartners.com
```

If this says `Not Found`, the bucket must be recreated before any deploy can work (CloudFront's origin is `princetontechnologypartners.com.s3-website-us-east-1.amazonaws.com`):

```sh
aws s3api create-bucket --bucket princetontechnologypartners.com --region us-east-1
aws s3 website s3://princetontechnologypartners.com --index-document index.html --error-document index.html
aws s3api put-public-access-block --bucket princetontechnologypartners.com \
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false"
aws s3api put-bucket-policy --bucket princetontechnologypartners.com --policy '{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "PublicReadForWebsiteEndpoint",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::princetontechnologypartners.com/*"
  }]
}'
```

## 1. Create the GitHub OIDC identity provider (once per AWS account)

Skip if `aws iam list-open-id-connect-providers` already lists `token.actions.githubusercontent.com`.

```sh
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
```

(Console alternative: IAM → Identity providers → Add provider → OpenID Connect, URL `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`.)

## 2. Create the deploy role

The trust policy only lets workflows running on the `main` branch of `cacheravi/PrincetonTechPartners` assume the role. The permissions policy only allows listing/writing this one bucket and invalidating this one distribution.

```sh
aws iam create-role \
  --role-name github-deploy-princetontechpartners \
  --assume-role-policy-document file://.github/aws/github-oidc-trust-policy.json \
  --max-session-duration 3600

aws iam put-role-policy \
  --role-name github-deploy-princetontechpartners \
  --policy-name deploy-site \
  --policy-document file://.github/aws/deploy-permissions-policy.json
```

The role ARN will be `arn:aws:iam::066196453540:role/github-deploy-princetontechpartners`.

## 3. Set the GitHub repository variables

GitHub → repo → Settings → Secrets and variables → Actions → **Variables** tab → New repository variable, once for each:

| Name | Value |
|---|---|
| `AWS_DEPLOY_ROLE_ARN` | `arn:aws:iam::066196453540:role/github-deploy-princetontechpartners` |
| `S3_BUCKET` | `princetontechnologypartners.com` |
| `CLOUDFRONT_DISTRIBUTION_ID` | `E13UKT5BMSP8OM` |
| `AWS_REGION` (optional) | `us-east-1` (the default if unset) |

These are variables, not secrets: none is sensitive, and only `main` on this repo can assume the role. The workflow fails with a clear error naming any variable that is missing.

## 4. Clean up old credentials

If you created `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` repo secrets, delete them, and deactivate/delete the matching IAM access key. The workflow no longer uses them.

## 5. Test

GitHub → Actions → "Deploy to S3 + CloudFront" → Run workflow (branch `main`), or push to `main`. Then load https://princetontechnologypartners.com.
