# IAM Lab 01 – Create User, Group, and Test Permissions

## 🧭 Objective
Learn how IAM users inherit permissions from groups, and validate access using the IAM Policy Simulator.

---

## 🧪 Steps Performed

### 1️⃣ Create IAM Group
- Created a group named **Developers**
- Attached AWS managed policy **AmazonS3ReadOnlyAccess**

### 2️⃣ Create IAM User
- Created IAM user: **lab-user-1**
- Did not assign admin privileges or console password

### 3️⃣ Add User to Group
- Added **lab-user-1** to the **Developers** group
- User now inherits S3 read-only permissions

### 4️⃣ Test Permissions (Policy Simulator)
Tested the following actions for **lab-user-1**:

| Action | Expected | Result |
|--------|----------|--------|
| `s3:ListBucket` | Allowed | ✔ Allowed |
| `s3:PutObject` | Denied | ❌ Denied |

This demonstrates how group-based permissions and least privilege work.

---

## 📘 What I Learned

- Users inherit all permissions from any IAM group they belong to  
- AWS managed policies (like S3ReadOnlyAccess) simplify permission setup  
- IAM Policy Simulator helps validate access without switching users  
- `AmazonS3ReadOnlyAccess` allows **Get** and **List** actions but not **Put** or **Delete**  
- IAM is the foundation of AWS security and access management  

---

## 📄 Relevant Policy (AmazonS3ReadOnlyAccess)

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:Get*",
                "s3:List*"
            ],
            "Resource": "*"
        }
    ]
}
