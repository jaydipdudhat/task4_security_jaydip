# Task 4 – Cloud Security (IAM, Encryption & Policies)

## 📌 Objective
Implement **IAM policies, secure storage, and data encryption** on AWS.

## 🚀 Steps Followed
### Part A: IAM User & Policy
1. Created a new **IAM User** with programmatic access.
2. Attached **AmazonS3ReadOnlyAccess** policy for least privilege.
3. Downloaded **Access Keys** for AWS CLI.

### Part B: S3 Encryption
1. Opened S3 bucket → **Properties → Default Encryption**.
2. Enabled **AES-256 Server-Side Encryption**.

### Part C: Permission Testing
1. Configured AWS CLI with IAM user credentials:
   ```bash
   aws configure
   ```
2. Verified **list access** (working) and **upload/delete** (restricted).

## 📷 Screenshots
- IAM User & Policy → ![IAM](./screenshots/iam.png)  
- S3 Encryption Enabled → ![Encryption](./screenshots/encryption.png)  
- CLI Test with Permissions → ![CLI](./screenshots/cli-test.png)

## ✅ Outcome
- IAM user created with restricted access.
- S3 bucket encryption successfully enabled.
- Verified least-privilege principle using CLI tests.

## 📑 Report
Detailed explanation is included in **Security-Report.pdf**.
