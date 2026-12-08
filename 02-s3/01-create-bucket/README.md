# Creating an S3 Bucket

## Objective
Create an S3 bucket, add a folder, and upload an object to it.

## Steps

### 1. Bucket Created
Created a general purpose bucket in Europe (Stockholm) `eu-north-1`.

![Bucket created](Creating-an-S3-Bucket/01-bucket-created.png)

### 2. Folder Created
Added a folder named `my pictures/` to organize objects.

![Folder created](Creating-an-S3-Bucket/02-folder-created.png)

### 3. Object Uploaded
Uploaded a JPG image (75.2 KB) using the Standard storage class.

![Object uploaded](Creating-an-S3-Bucket/03-object-uploaded.png)

## What I Learned
- Bucket names must be globally unique in the shared namespace.
- S3 folders are really key name prefixes, not actual directories.
