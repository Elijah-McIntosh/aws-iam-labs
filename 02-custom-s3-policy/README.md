# IAM Lab 02 – Custom S3 Policy (ListBucket Only)

## 🧭 Objective
Create a custom IAM policy that allows a user to list objects in a specific S3 bucket and validate the permissions using the AWS Policy Simulator.

---

## 🧪 Steps Performed

### 1️⃣ Identify S3 Bucket
- Used an existing S3 bucket named **elijah-iam-labs-bucket**
- This will be the only bucket the IAM user is allowed to list

### 2️⃣ Create Custom IAM Policy
- Went to IAM → Policies → Create Policy → JSON
- Entered the following custom JSON policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListSpecificBucketOnly",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::elijah-iam-labs-bucket"
    }
  ]
}
```
### 3️⃣ Attach Policy to IAM User
- Went to IAM → Users → **lab-user-1**
- Clicked **Add permissions**
- Selected **Attach policies directly**
- Added the **CustomListBucketOnly** policy to the user
- The user now has permission to list only the specific bucket

### 4️⃣ Test Permissions (Policy Simulator)
Used the AWS Policy Simulator:

https://policysim.aws.amazon.com/

Tested the following actions for **lab-user-1**:

| Action            | Expected | Result |
|-------------------|----------|--------|
| `s3:ListBucket`   | Allowed  | ✔ Allowed |
| `s3:PutObject`    | Denied   | ❌ Denied |
| `s3:DeleteObject` | Denied   | ❌ Denied |

This confirms that the custom policy only allows listing the bucket and denies write or delete actions.

---

## 📘 What I Learned

- How to craft a **custom IAM policy** using JSON  
- How S3 ARNs are structured (`arn:aws:s3:::bucket-name`)  
- The difference between AWS-managed policies and custom policies  
- How to attach a policy directly to an IAM user  
- How to validate permissions using the **AWS Policy Simulator**  
- How the **Principle of Least Privilege** is applied in real AWS scenarios  

---

## 📄 Relevant Policy (CustomListBucketOnly)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListSpecificBucketOnly",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::elijah-iam-labs-bucket"
    }
  ]
}
```
