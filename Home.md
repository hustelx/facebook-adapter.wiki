# Custom GitHub Actions Workflow

## Overview
This workflow automates the build, test, and deployment processes for our project. It can be manually triggered and includes steps for configuring AWS credentials, copying certificates, building Docker images, running tests, and deploying the application.

## Trigger
- **Manual Trigger:** This workflow can be triggered manually using the `workflow_dispatch` event.

## Environment Variables
The following environment variables are defined for use in the workflow:
- `AWS_ACCOUNT_ID: 264207711414`
- `AWS_REGION: us-east-1`
- `AWS_S3_BUCKET: cf-templates-n93qvf86sqph-us-east-1/pltpm-certs`
- `AWS_IAM_ROLE: staging-payment-experiment`

## Jobs

### 1. Build
**Name:** `staging-build`

**Permissions:**
- `contents: read`
- `id-token: write`

**Environment:** `staging`

**Runs On:** `self-hosted`

**Steps:**
1. **Checkout:**
   - Uses: `actions/checkout@v4`
   - Branch: `${{ github.event.inputs.branch }}`
2. **Configure AWS Credentials:**
   - Uses: `aws-actions/configure-aws-credentials@v4`
   - Role: `arn:aws:iam::${{ env.AWS_ACCOUNT_ID }}:role/${{ env.AWS_IAM_ROLE }}`
   - Region: `${{ env.AWS_REGION }}`
3. **Copy Certs from S3:**
   - Command: 
     ```sh
     aws s3 cp s3://${{ env.AWS_S3_BUCKET }}/wfgmoneylion_test_6938001218970177041500.p12 ./staging/wfgmoneylion.p12
     aws s3 cp s3://${{ env.AWS_S3_BUCKET }}/wfgmoneylion_6917370955440177041502.p12 ./wfgmoneylion.p12
     ```
4. **Build and Push to ECR:**
   - Uses: `MoneyLion/actions/ecr-build-push@main`
   - Environment: `staging`
   - Push: `true`

### 2. Test
**Name:** `run-test`

**Runs On:** `self-hosted`

**Steps:**
1. **Checkout:**
   - Uses: `actions/checkout@v4`
   - Branch: `${{ github.event.inputs.branch }}`
2. **Set up JDK 17:**
   - Uses: `actions/setup-java@v3`
   - Distribution: `temurin
