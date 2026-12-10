# IAM Policies and Roles

## Objective
Give an EC2 instance read-only access to a single S3 bucket using an IAM role, without storing any access keys on the instance.

## Steps

### 1. Test Bucket Created
Created an S3 bucket to test access against.

![Bucket created](images/01-bucket-created.png)

### 2. Custom Policy Created
Wrote a custom policy that allows only `s3:GetObject` and `s3:ListBucket`, restricted to this one bucket and its objects (least privilege).

![Policy created](images/02-policy-created.png)

### 3. IAM Role Created
Created a role for EC2 and attached the custom policy to it.

![Role created](images/03-role-created.png)

### 4. Role Attached to EC2 Instance
Launched a `t3.micro` instance and attached the role to it.

![Role attached](images/04-role-attached.png)

### 5. Accessing S3 from EC2 Using the Role
Connected to the instance, listed the bucket, and downloaded an object. No access keys were configured on the instance.

```bash
aws s3 ls s3://<bucket-name>/
aws s3 cp "s3://<bucket-name>/<file>" .
```

![S3 access from EC2](images/05-s3-access-from-ec2.png)

## What I Learned
- Roles give AWS services temporary credentials, so no access keys have to be stored on the server.
- A custom policy can limit access to specific actions and a specific bucket.
- The bucket ARN (for `ListBucket`) and the object ARN `/*` (for `GetObject`) are different resources.

## Cleanup
Terminated the EC2 instance and deleted the bucket, role, and policy.
