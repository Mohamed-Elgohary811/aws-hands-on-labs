# Creating an IAM User

## Objective
Create an IAM user, attach permissions, and verify its access key with the AWS CLI.

## Steps

### 1. IAM User Created
![User created](IAM-User-images/01-user-created.png)

### 2. Permissions Attached
![Permissions](IAM-User-images/02-permissions-attached.png)

### 3. Choosing Access Key Use Case
![Use case](IAM-User-images/03-access-key-use-case.png)

### 4. Access Key Created
![Access key](IAM-User-images/04-access-key-created.png)

### 5. Verifying Identity with AWS CLI
![CLI](IAM-User-images/05-verify-cli.png)

## What I Learned
- Access keys are long-term credentials and must never be shared or committed.
- Users should get only the permissions they need (least privilege).

## Cleanup
Deleted the access key and removed the saved CLI credentials.
