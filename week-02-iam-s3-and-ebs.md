# Week 2 — IAM, S3, and EBS

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 04:02:33 | **Videos:** 27

This file covers the second week of the course: IAM (users, groups, policies, roles and best practices), Amazon S3 (fundamentals, buckets and objects, storage classes, lifecycle policies, versioning, security and static website hosting), and Amazon EBS volume types. Each video has its own section with the video link, the key points, the important things to remember, and an example where the video gives one.

## Table of Contents

28. [IAM Fundamentals Part I](https://www.youtube.com/watch?v=-JpzWRaXf3Y) — 00:05:22
29. [IAM Fundamentals Part II](https://www.youtube.com/watch?v=F6qCj58TcSY) — 00:05:03
30. [Creating IAM Users and Groups](https://www.youtube.com/watch?v=SqirS_5BN88) — 00:09:43
31. [IAM Policies and Permissions Part I](https://www.youtube.com/watch?v=HP-WuRmeOnE) — 00:08:54
32. [IAM Policies and Permissions Part II](https://www.youtube.com/watch?v=hyntsni8jUs) — 00:07:10
33. [IAM Roles and Temporary Credentials](https://www.youtube.com/watch?v=hFUwkWqmWtk) — 00:07:11
34. [Working with IAM Policies Part I](https://www.youtube.com/watch?v=vhn1FmNM1pU) — 00:13:40
35. [Working with IAM Policies Part II](https://www.youtube.com/watch?v=six_x0vXY2E) — 00:13:51
36. [IAM Security Best Practices](https://www.youtube.com/watch?v=Mn8FoxogTuU) — 00:07:14
37. [Building a Career in Cloud Computing - Part II](https://www.youtube.com/watch?v=KOwhy9XjjrQ) — 00:08:56
38. [Amazon S3 Fundamentals Part I](https://www.youtube.com/watch?v=NbcN2ud-7M8) — 00:10:01
39. [Amazon S3 Fundamentals Part II](https://www.youtube.com/watch?v=ZSkUgbPQqX8) — 00:09:51
40. [S3 Buckets and Objects Management Part I](https://www.youtube.com/watch?v=_SUGYv0YFdY) — 00:12:51
41. [S3 Buckets and Objects Management Part II](https://www.youtube.com/watch?v=Y6EV8aKCCyw) — 00:09:19
42. [S3 Buckets and Objects Management Part III](https://www.youtube.com/watch?v=T2-vLx2tzgo) — 00:13:07
43. [S3 Storage Classes Part I](https://www.youtube.com/watch?v=JcuhAKirNtI) — 00:08:14
44. [S3 Storage Classes Part II](https://www.youtube.com/watch?v=5EG5S8bJaP4) — 00:07:38
45. [S3 Lifecycle Policies and Versioning Part I](https://www.youtube.com/watch?v=8IJawjujGS8) — 00:06:53
46. [S3 Lifecycle Policies and Versioning Part II](https://www.youtube.com/watch?v=yAYx3LqvQDg) — 00:08:56
47. [S3 Lifecycle Policies and Versioning Part III](https://www.youtube.com/watch?v=wsv7OGMuKNg) — 00:14:32
48. [S3 Security and Access Control Part I](https://www.youtube.com/watch?v=c0c7M4-ju7U) — 00:08:57
49. [S3 Security and Access Control Part II](https://www.youtube.com/watch?v=6xSlDGw7yVI) — 00:09:25
50. [S3 Bucket Creation and Configuration](https://www.youtube.com/watch?v=eXWN7rKWC5c) — 00:10:08
51. [S3 Static Website Hosting Part I](https://www.youtube.com/watch?v=CRicKck-UkE) — 00:04:28
52. [S3 Static Website Hosting Part II](https://www.youtube.com/watch?v=cRW_5_O902E) — 00:03:35
53. [Amazon EBS Volume Types Part I](https://www.youtube.com/watch?v=lKK6blgm1kQ) — 00:09:01
54. [Amazon EBS Volume Types Part II](https://www.youtube.com/watch?v=4tL7Dxx6CNk) — 00:08:31

---

## 28. IAM Fundamentals Part I
**Duration:** 00:05:22 | **Video:** https://www.youtube.com/watch?v=-JpzWRaXf3Y

**What this video is about:** What IAM is, the problem it solves, and its four main building blocks — users, groups, roles, and policies.

**Key Points:**
- Without IAM, every user in an AWS account has total, unrestricted access — anyone can go anywhere and change any setting.
- With IAM, every user gets permissions only according to their job and needs. For example, an admin gets admin privileges, a developer gets developer privileges, and a finance person gets finance privileges — so a developer cannot change finance settings and a finance person cannot touch another department's resources.
- The **root user** has all permissions in the account and can change everything. **IAM users** get only the permissions you give them according to their responsibilities.
- If the root user is compromised, the whole account is at risk because the root user has all permissions. If an IAM user is compromised, the damage is limited to only the area that user's permissions cover.
- IAM has four major components:
  - **Users** — individual identities you can give to a person or an application.
  - **Groups** — a collection of users.
  - **Roles** — identities used temporarily, mostly for AWS services like EC2 or Lambda.
  - **Policies** — JSON documents that define which permissions are allowed or denied.
- IAM solves two problems:
  - **Authentication** — "Who are you?" It checks your identity, like when you log in with a username and password.
  - **Authorization** — "What can you do?" After login, AWS checks what permissions the logged-in user has and what they are allowed to do.
- In the IAM console, the left navigation bar shows Users, User Groups, Policies, and Roles. You can also see the account ID and the IAM sign-in URL, which IAM users use to log in.

**Important things to remember:**
- Never use the root user for daily work — create IAM users instead.
- Root user compromise = full account compromise; IAM user compromise = limited damage.
- The four IAM components are users, groups, roles, and policies.
- Authentication = who you are; authorization = what you can do.

**Example:** A company has an admin, a developer, and a finance member. IAM gives each person only the permissions of their own job, so the developer cannot work on finance and the finance person cannot change another department's things.

---

## 29. IAM Fundamentals Part II
**Duration:** 00:05:03 | **Video:** https://www.youtube.com/watch?v=F6qCj58TcSY

**What this video is about:** The two types of IAM user access (console access and programmatic access), IAM groups, and password policies.

**Key Points:**
- When you create an IAM user, AWS asks whether the user needs **console access**.
  - **Console access** is needed when the user will work through the AWS Management Console — for example, a developer who launches EC2 instances, S3 buckets, or Lambda functions from the console. The user gets a username and a temporary password.
- **Programmatic access** is for applications, the AWS CLI, and SDKs (Software Development Kits) that need access to your AWS account.
  - Instead of a username and password, programmatic access uses an **access key** and a **secret access key**.
  - The **access key** is like a username; the **secret access key** is like a password.
  - The secret access key is shown only **one time** when it is created. Download it immediately — you cannot see it again later.
  - Never hard-code access keys and secret access keys in your code — this is a big security vulnerability.
  - Never push access keys into a Git repository or GitHub — if the repo is compromised, your AWS account can be compromised too. Anyone with your keys can use your account and exploit the permissions you gave.
- **IAM groups** are a collection of IAM users.
  - If you have 50 developers, giving each one permissions separately is very hectic. Instead, create one group (for example, "Developer Group"), attach the developer permissions to the group once, and add all users to it.
  - Every user added to a group automatically inherits all the group's permissions. Even a user with no permissions of their own gets the group's permissions as soon as they join it.
  - Groups make permissions easy to manage.
- AWS provides many **pre-built AWS managed policies**, such as:
  - **AdministratorAccess** for admins (full access to all services and actions).
  - **PowerUserAccess** for developers.
  - **ReadOnlyAccess** for read-only users — they can see things but cannot create, update, or delete anything. There are also service-specific read-only policies, like EC2 ReadOnly or S3 ReadOnly.
- After creating an IAM user, you also set a password. Many rules and compliance requirements define what a password should look like. If your password requirements are different from the AWS default, you can change the password policy after creating the user.

**Important things to remember:**
- Console access = username + password (for humans using the console). Programmatic access = access key + secret access key (for CLI, SDKs, and applications).
- The secret access key is shown only once — download it right away.
- Never put access keys in code or in GitHub.
- A group member inherits all the group's permissions automatically.
- AWS managed policies include AdministratorAccess, PowerUserAccess, and ReadOnlyAccess.

**Example:** You have 50 developers. Instead of giving permissions to each of the 50 users one by one, create a Developer Group, attach the developer permissions to the group, and add all 50 users — every user gets the same permissions automatically.

---

## 30. Creating IAM Users and Groups
**Duration:** 00:09:43 | **Video:** https://www.youtube.com/watch?v=SqirS_5BN88

**What this video is about:** A hands-on walkthrough in the AWS console — creating an IAM user, testing its login, creating its access keys, creating a group, and changing the password policy.

**Key Points:**
- To open IAM, search "IAM" in the top search bar of the AWS console and click the IAM icon. The left side shows Roles, Policies, Users, and User Groups.
- **Creating an IAM user:**
  - Click Users, then Create user. Give a username — for example, `dev-user` for a developer.
  - Tick "Provide user access to the AWS Management Console" if this user is a real person who needs console access.
  - Choose an auto-generated password, and tick "User must create a new password at next sign-in" (recommended) so the user sets their own password at first login and the auto-generated one is replaced.
  - You can add the user to groups, copy permissions, or attach policies directly — but in this video the user is created with no permissions first.
  - After clicking Create user, you see the console sign-in URL, username, and password. Download the **CSV file** so you have the credentials saved safely.
- **Testing the new user:**
  - Open the sign-in URL in a private/incognito window and log in with the username and auto-generated password.
  - Because "must create a new password at next sign-in" was ticked, AWS asks you to change the password: enter the old password, then set and confirm the new one.
  - After login, the user has no permissions, so AWS shows "Access Denied" — for example, trying to open EC2 instances gives an error that you do not have permission to see the data. This proves the user starts with zero access.
- **Creating access keys:**
  - Open the user, go to the **Security credentials** tab, and click Create access key.
  - AWS shows several use-case options and suggests better alternatives, because using access keys is an old method — AWS now recommends other ways where possible. For this practical, the instructor selects "Other".
  - The access key (username) and secret access key (password) are shown. If you leave this screen, you cannot see the secret access key again — you must generate new keys if you lose it.
  - Download the CSV file to save both keys.
  - The Security credentials tab shows when the key was created and when it was last used.
  - If a key is compromised, delete it and generate a new one. If you are not using a key, at least **deactivate** it; if you do not need it at all, **delete** it.
- **Creating a user group:**
  - Click Create group, give it a name — for example, "Developer Group".
  - Adding users to the group is optional at this step — the instructor adds the `dev-user`.
  - You can also attach permissions/policies to the group here (covered in detail in later lectures). In this video the group is created with one user and no permissions.
- **Changing the password policy:**
  - In the left navigation, click **Account settings** — the first option is the password policy.
  - The AWS default password policy is: minimum length 8 characters, and password strength must include at least 3 of the character types (uppercase, lowercase, numbers, symbols).
  - You can edit it to a custom policy — for example, your company may require at least 12 characters with at least one uppercase, one lowercase, and one number.
  - Other options include: password expiration (for example, expire after 30 days so users must create a new password), password expiration requires administrator reset (so a password cannot expire without an admin's approval), allow users to change their own password, and prevent password reuse — you can set how many old passwords AWS remembers so users cannot reuse them.

**Important things to remember:**
- A new IAM user has no permissions by default — you will see "Access Denied" until you attach a policy.
- Always download the CSV file after creating a user or an access key.
- The secret access key is shown only once; if you lose it, you must create new keys.
- Deactivate unused access keys; delete keys you no longer need or that are compromised.
- A group can be created with users but no permissions — permissions are attached separately.

**Example:** The instructor creates `dev-user` with console access and an auto-generated password, logs in as that user in an incognito window, changes the password at first login, and then sees "Access Denied" when opening EC2 — proving the user has no permissions yet.

---

## 31. IAM Policies and Permissions Part I
**Duration:** 00:08:54 | **Video:** https://www.youtube.com/watch?v=HP-WuRmeOnE

**What this video is about:** What an IAM policy is, its JSON structure (Version, Statement, Effect, Action, Resource, Condition), the allow-vs-deny rules, and the ARN format.

**Key Points:**
- An **IAM policy** is a JSON document that mentions what to allow, what to deny, which actions, and which resources. Policies can be attached to users, groups, and roles.
- Without a policy, you cannot access any AWS resource or dashboard — as seen in the last lecture, a user with no policy gets access denied.
- **Structure of a policy (JSON document):**
  - **Version** — the policy language version, for example `2012-10-17`. It stays the same in most IAM policies.
  - **Statement** — an array that holds the permissions. AWS reads it and applies it according to the policy.
  - **Effect** — the first item inside a statement. It has only two values: **Allow** (allow the items mentioned below it) or **Deny** (deny them). There is no third option.
  - **Action** — the API action to allow or deny, for example `s3:GetObject` (get an object from S3) or `s3:ListBucket` (list the buckets you created). Actions are written in an array, so you can mention more than one action.
  - **Resource** — which AWS resources the action applies to. To mention all resources, write a wildcard `*`. To mention a specific resource, write its ARN.
  - **Condition** — extra conditions, for example an IP address. A policy can say it only works when the request comes from a specific IP subnet, like `203.0.113.0/24`. IP addresses and subnets are covered in detail in later sections.
- A full example from the video: Allow `s3:ListAllMyBuckets` on all S3 resources, but only when the request comes from the given IP subnet — otherwise it is denied.
- Policies are written **declaratively** — you write what permissions to allow and what to deny.
- **Allow vs Deny evaluation rules:**
  - By default, AWS **denies** everything. If you have not created any policy or mentioned any effect, the default is deny. A user gets access only when you grant Allow.
  - If you have many policies, an explicit **Deny always wins** over Allow. If one policy allows `s3:GetObject` and another denies `s3:GetObject`, the Deny policy works and access is blocked.
- **ARN (Amazon Resource Name)** — the unique ID of a resource. Use it when you want to mention a specific resource instead of all resources (`*`).
  - ARN format: `arn:aws:<service>:<region>:<account-id>:<resource>`.
  - Example for S3: `arn:aws:s3:::mybucket/*` — this means the bucket named `mybucket` and all objects inside it.
  - For a specific file or folder: `arn:aws:s3:::mybucket-name/myfolder/myfile.txt`.
  - The ARN starts with `arn`, then `aws`, then the service name (S3, EC2, and so on), then the region (for example `us-east-1`), then the AWS account ID, then the specific resource name.
- A real-life policy example from the video has two statements:
  - **Sid (Statement ID)** — a description of what the statement does, for example "Allow List Bucket" and "Read Objects". Sid is optional and just describes the statement.
  - First statement: Effect Allow, Action `s3:ListBucket`, Resource = the buckets only.
  - Second statement: Effect Allow, Action for reading objects, Resource = the objects inside the bucket.

**Important things to remember:**
- A policy is a JSON document: Version, Statement, Effect, Action, Resource, Condition.
- Effect has only two values: Allow and Deny.
- By default, everything is denied — access needs an explicit Allow.
- An explicit Deny always beats an Allow.
- `*` means all resources or all actions; an ARN names one specific resource.
- ARN format: `arn:aws:service:region:account-id:resource`.
- Common S3 actions: `s3:GetObject` (download/read an object), `s3:ListBucket` (list buckets), `s3:ListAllMyBuckets` (list all your buckets).

**Example:** A policy that allows `s3:ListAllMyBuckets` on all S3 resources, but only when the request comes from the IP subnet `203.0.113.0/24`. The same policy also shows how an ARN like `arn:aws:s3:::mybucket/*` limits the permission to one specific bucket.

---

## 32. IAM Policies and Permissions Part II
**Duration:** 00:07:10 | **Video:** https://www.youtube.com/watch?v=hyntsni8jUs

**What this video is about:** The three types of IAM policies, the common AWS managed policies, how group permissions are inherited, and resource-based policies.

**Key Points:**
- There are **three types of policies**:
  1. **AWS managed policies** — already created and pre-defined by AWS. You can use them directly without creating anything.
  2. **Customer managed policies** — policies you create yourself when no AWS managed policy fits your need. You write a JSON document according to your own requirements and reuse it later.
  3. **Inline policies** — policies you add directly while creating a user or group. An inline policy is attached directly to that one user or group, it is not defined separately, and you **cannot reuse it** for another user or group.
- **Common AWS managed policies:**
  - **AdministratorAccess** — allows all services and all actions. Use it only when a user really needs almost everything. It is **not recommended** to give AdministratorAccess to every user.
  - **ReadOnlyAccess** — allows you to see everything, but only read-only. For example, you can see you have five S3 buckets, but you cannot create, update, or delete a bucket or change its policy.
  - **Service-specific policies** — for example, **AmazonS3FullAccess** gives full access to S3 only; if you try an action in EC2, it is denied by default. There are also service-specific read-only policies, like S3 ReadOnly or EC2 ReadOnly.
- **How group policies work:** When you attach a policy to a group, every user in that group inherits it. For example, if three users are in an "Admin Group" and you attach AdministratorAccess to the group, all three users get those permissions.
  - Best practice: create different groups according to job responsibilities — for example, Development, Finance, Administrator — and attach each group the policies of its own field. That way no one gets extra access to another department or resource.
- **Resource-based policies** — a different kind of policy:
  - So far, the policies discussed are **identity-based policies**: they attach to a principal (a user, group, or role).
  - A **resource-based policy** attaches directly to the **resource itself**, not to a user, group, or role. The best example is an **S3 bucket policy**: if only one or two users should access a bucket, you add a policy on the bucket saying only those users can access it — anyone else gets access denied.
  - A resource-based policy looks almost 100% the same as an identity-based policy in JSON, with one extra element: **Principal**. Principal says **who** this policy applies to — which user, group, or role.
  - In the S3 bucket policy example, the Principal is an ARN of an IAM user, like `arn:aws:iam::<account-id>:user/<username>`, which names the user who gets access.
  - Common uses of resource-based policies: S3 bucket policies, and later SQS queues, SNS topics, and KMS keys.

**Important things to remember:**
- Three policy types: AWS managed, customer managed, and inline.
- Inline policies cannot be reused — they belong to one user or group only.
- AdministratorAccess = all services, all actions; do not give it to everyone.
- ReadOnlyAccess = see everything, change nothing.
- Group members inherit all the group's policies.
- Identity-based policies attach to users, groups, and roles. Resource-based policies attach to the resource and use a Principal element to say who the policy applies to.

**Example:** Three users are added to an Admin Group and the group gets AdministratorAccess — all three users now have admin permissions. And an S3 bucket policy can say that only User A and User B may access that bucket, and everyone else is denied.

---

## 33. IAM Roles and Temporary Credentials
**Duration:** 00:07:11 | **Video:** https://www.youtube.com/watch?v=hFUwkWqmWtk

**What this video is about:** What IAM roles are, why they exist, how they work with STS temporary credentials, and their common use cases.

**Key Points:**
- An **IAM role** is used when you need to give access to a user or a service **only for a short period of time** — temporary access. Instead of attaching a policy directly to an entity and giving it full access all the time, a role gives temporary access.
- A role can be attached to a principal (user or group) or to a resource such as an EC2 instance server.
- How it works: an entity (a user, service, application, or AWS user) **assumes** a role — it picks the role, and the role's attached IAM policy gives it those permissions. The entity can then access only the specific services the policy allows.
- **The problem roles solve:** In the early days of cloud computing, if an application needed to access another resource, people created an access key for an IAM user. An access key is a static credential (username + secret access key as password).
  - If you place those access keys on a server, it is a security vulnerability. If you do not rotate them on time, or they become public, your credentials can be compromised.
  - Also, an instance does not need access to a resource all the time.
  - With a role, an EC2 instance that needs S3 access simply picks the IAM role and gets S3 access. Once it finishes its S3 work, the role is taken away — so the instance does not have S3 access all the time, and no one can use your credentials to access the bucket.
- A role is made of **two policies**:
  1. **Trust policy** — says **who can assume this role**, who can pick or access it.
  2. **Permission policy** — says **which resources this role is allowed to access**.
  - Both policies have the same JSON structure seen in IAM policies (Version, Effect, Principal/Action, and in the permission policy also Statement, Actions, and Resources). When you combine the trust policy and the permission policy, you have a complete IAM role.
- **How a role works — STS and temporary credentials:**
  - IAM roles are built on **AWS STS (Security Token Service)**, a built-in AWS service that provides a token.
  - When an entity (EC2 instance, Lambda function, user, or application) assumes a role, it requests a token from STS. STS generates a **short-lived, secure token**.
  - The token carries the permissions of the role — which resources the entity can access. If a resource is allowed, access is given; otherwise it is denied.
  - A token contains: an **access key**, a **secret access key**, a **session token**, and an **expiration** time.
  - The key point is the **expiration**: the token expires at a specific time. If you try to use the same token after one hour, you cannot access those resources with it. That is why role access is temporary and short-lived.
- **Common use cases:**
  - An EC2 instance needs to access S3, DynamoDB, or CloudWatch.
  - A Lambda function needs to access S3, DynamoDB, or SNS topics.
  - In today's enterprises, it is a **best practice to use IAM roles** instead of giving long-term credentials (access keys) to services.

**Important things to remember:**
- Roles = temporary access; policies attached directly = permanent access.
- Never put static access keys on a server — use a role instead.
- A role has two parts: a trust policy (who can assume the role) and a permission policy (what the role can access).
- STS (Security Token Service) issues short-lived tokens.
- A temporary token has an access key, a secret access key, a session token, and an expiration time.
- EC2 → S3, DynamoDB, CloudWatch and Lambda → S3, DynamoDB, SNS are the classic role use cases.

**Example:** An EC2 instance needs to read files from an S3 bucket. Instead of storing an access key on the instance, you attach an IAM role to the instance. The instance assumes the role, gets a short-lived token from STS, does its S3 work, and when the work is done the access goes away.

---

## 34. Working with IAM Policies Part I
**Duration:** 00:13:40 | **Video:** https://www.youtube.com/watch?v=vhn1FmNM1pU

**What this video is about:** A hands-on walkthrough — looking at AWS managed policies, creating a customer managed policy (visual editor, JSON, and Amazon Q), attaching policies to a group and a user, and enabling MFA for an IAM user.

**Key Points:**
- Open the IAM console (search "IAM" or click it on the dashboard). You can see the users and groups created in earlier lectures.
- **AWS managed policies:**
  - Go to Policies in the left menu. The policy types include AWS managed and AWS managed job function policies.
  - **Job function** means policies made for a job — for example, if a department is Billing, you assign billing policies; if someone is a database administrator, you assign database-type policies.
  - Example: **AdministratorAccess** — open it and you see its JSON: Version, a Statement array, Effect Allow, Action `*` (all actions) and Resource `*` (all resources). `*` is a wildcard — wherever a `*` is mentioned, it means "all" or "everything".
  - Billing policies are very detailed, with separate actions listed. Database policies cover services like CloudWatch, Data Pipeline, DynamoDB, EC2, IAM, and Logs. AWS has already understood different job functions and created ready-made policies for them — you can attach them directly to users and groups.
  - You do not need to understand every policy's definition and example right now — you will understand them one by one with time.
- **Creating a customer managed policy:**
  - Click **Create policy**. You get a permissions dashboard with two options: **Visual** editor and **JSON** editor.
  - Most users create policies through the Visual editor, but if you know how to write JSON and are fluent in AWS policies, you can write the JSON directly. As you change things in the Visual editor, the JSON updates at the same time.
  - Example: choose S3 as the service, then choose which S3 actions to allow — you can click All actions, or pick specific actions like List. Then choose the resources: specific resources or **All resources**.
  - If you select All resources with all actions, AWS shows a warning: "The wildcard `*` may be overly permissive for the selected actions." The lesson is: do not give every user all permissions — give only the permissions they need, as the security best practices lecture will explain.
  - You can click **Add more permissions** to add a different service, its actions, and its resources, one by one.
  - In the JSON view you can see the same policy: Effect Allow, Action `s3:*` (all S3 actions), Resource `*` (all resources).
  - **Amazon Q** (AWS's AI assistant) is also built into the policy editor. You can describe your requirement in words and Amazon Q generates the policy JSON for you. You can also ask it to explain a policy JSON you do not understand, or to create a full policy from scratch.
  - Example in the video: the instructor asks Amazon Q for a policy that only allows List permissions on S3 and EC2 — so a user with this policy can only list items in EC2 and S3 and nothing more. The generated JSON has Effect Allow, Actions like `ec2:Describe*` and `s3:List*` / `s3:GetBucket*`, on all resources. You can copy this JSON and paste it into the JSON editor.
  - Give the policy a descriptive name (for example, one that says it gives List access on EC2 and S3) and click **Create policy**. Now a customer managed policy is created.
- **Attaching a policy to a group:**
  - Go to User groups and click the Admin Group. In the Permissions tab, there are no permissions yet.
  - Since it is an admin group, attach AdministratorAccess. You can either **Attach policies** or **Create inline policy**.
  - An inline policy attaches only to this group and cannot be reused anywhere else, so it is generally not recommended unless you have a specific requirement.
  - Choose Attach policies, then pick from Customer managed (the policy you just created) and AWS managed job function policies. Select **AdministratorAccess** and click Attach policy. After a short time, the policy is attached to the group — and every user in the group inherits it, as discussed in earlier lectures.
- **Attaching a policy to a user (three ways):**
  - Open the user (here, the admin user). The user dashboard shows the user's ARN (Amazon Resource Name) and permission policies.
  - This user was already in the Admin Group, so the AdministratorAccess policy from the group is already applied to the user.
  - To add separate permissions to a user, you can: (1) create an inline policy for the user, (2) attach a policy directly from customer managed or AWS managed policies, or (3) add the user to a group (the best practice).
  - In the Add permissions screen, AWS shows three options: **add user to group** (best practice), **copy permissions** from another user (give this user the same permissions as another user), or **attach policies directly**.
  - In the video, the instructor attaches the customer managed policy directly to the user. But because the user already has full AWS access through AdministratorAccess from the group, the new list-only policy has no visible extra effect.
- **Enabling MFA for an IAM user:**
  - In the last lectures, MFA was enabled for the root user. Now MFA is enabled for the IAM user, since this user will be used from now on.
  - Open the user, go to the **Security credentials** tab, and click **Assign MFA**. You can add, change (remove and resync), or remove MFA from here.
  - Give a descriptive name, then choose the MFA method. Options include an **authenticator app**, a **passkey** or **security key** (fingerprint, Face ID, screen lock), or a **hardware token** (a device that generates a code on a timer, which some companies require).
  - The easiest method is the authenticator app, since almost everyone has an Android or iOS phone. Click Next and follow the steps:
    1. Install a compatible app such as Google Authenticator, Duo Mobile, or Authy on your phone or computer.
    2. Open the app, tap the **+** icon at the bottom right, and choose **Scan a QR code**.
    3. On your PC, click **Show QR code** and scan it with the app.
    4. To sync, AWS asks for **two MFA codes**: enter the first code, wait 30 seconds for the next code to generate, then enter the second code and click Add MFA. MFA is now successfully enabled for the IAM user.

**Important things to remember:**
- `*` (wildcard) means all actions or all resources — AdministratorAccess is Action `*` on Resource `*`.
- Job function policies are ready-made for a job: billing, database admin, and so on.
- You can create a policy with the Visual editor or the JSON editor; both stay in sync.
- Amazon Q can generate or explain a policy JSON from a plain-language requirement.
- An inline policy is attached to only one user or group and cannot be reused — generally not recommended.
- Three ways to give a user permissions: add to a group (best practice), copy permissions from another user, or attach policies directly.
- MFA setup needs two consecutive codes (30 seconds apart) to sync the authenticator app.
- MFA options: authenticator app, passkey/security key, or hardware token.

**Example:** The instructor uses Amazon Q to generate a list-only policy (list items in EC2 and S3, nothing else), creates it as a customer managed policy, attaches AdministratorAccess to the Admin Group, and then enables MFA for the admin user with Google Authenticator by scanning the QR code and entering two codes.

---

## 35. Working with IAM Policies Part II
**Duration:** 00:13:51 | **Video:** https://www.youtube.com/watch?v=six_x0vXY2E

**What this video is about:** A hands-on walkthrough — testing policies with the IAM Policy Simulator, then creating an IAM role and using it from an EC2 instance to access S3 with the AWS CLI.

**Key Points:**
- **Testing policies with the IAM Policy Simulator:**
  - AWS gives a specific tool for this: the **IAM Policy Simulator**. It automatically authenticates with your account and loads your users, groups, and roles. You can select a user, group, or role to test.
  - Example: select the `dev-user` and check whether it can access S3. Filter by the S3 service, then select actions one by one — or use Select all / Deselect all. The instructor selects only **PutObject** (upload an object to S3) and clicks **Run Simulation**.
  - The result is **Allowed** or **Denied**. Here the result is **implicitly denied — no matching statements**, because the dev-user's only policy is a change-password policy: the user can only change their own account password and cannot do anything else in AWS.
  - To see what an Allowed result looks like, the instructor selects the admin user and the custom list policy created in the last lecture, and tests PutObject again — still denied, because the policy only allows List permissions.
  - Then the instructor selects **ListBuckets** and runs the simulation — now the result is Allowed: the user can list S3 buckets but cannot put (upload) objects.
  - The simulator saves you from creating a policy, attaching it, and then randomly testing it against a real resource. You can check a policy end-to-end before using it. You can also sign out, create different policies right inside the simulator, and test them there.
- **Using an IAM role in practice — EC2 accessing S3:**
  - The instructor already has an EC2 instance. The goal: access S3 from the EC2 instance's command line (CLI).
  - First, try `aws s3 ls` from the instance's CLI without any credentials. It fails with **"Unable to locate credentials. You can configure credentials by running aws configure."**
  - But adding AWS access keys and secret keys inside the EC2 instance is **not a best practice**. The right way is an IAM role.
  - **Step 1 — Create the policy:** Go to IAM → Create policy. Use Amazon Q again: ask for a policy that allows Get, Update, Delete, Download, and Upload actions on the S3 resource. Amazon Q generates a detailed policy (ListBucket, Bucket Versions, and more). Copy it, paste it into the JSON editor, click Next, name it **S3 Access Role** (in the video the policy is named this way so it can be attached to the role), and click Create policy. It allows limited S3 access — list, permission management, read, and write.
  - **Step 2 — Create the role:** Go to Roles in the left menu and click **Create role**. AWS asks what the role is for — choose **EC2** (the use case is a basic EC2 instance). Click Next, select the customer managed policy you just created, click Next, and name the role **EC2S3 Limited Access**. The description says "Allows EC2 instances to call AWS services on your behalf" — you can change it or keep it. Click Create role. The role is now created.
  - **Step 3 — Attach the role to the instance:** Go to the EC2 instance → Actions → Security → **Modify IAM role**. Select the role you just created (you can also create a new role from here) and attach it. To verify, select the instance → Security tab — the IAM role should be mentioned there. Click the role to open and confirm its details.
  - **Step 4 — Check the security group:** Before connecting, double-check that **port 443** is open in both inbound and outbound rules. The instance needs HTTPS traffic (inbound and outbound) to communicate with AWS.
  - **Step 5 — Verify from the instance:** Connect to the instance and run `aws sts get-caller-identity`. The output shows you have assumed the IAM role named **EC2S3 Limited Access**, with its role ID.
  - **Step 6 — Use S3:** Run `aws s3 ls` — now the S3 buckets are shown, including a bucket named **digiskills-s3-role-test** in the same region.
  - **Step 7 — Upload a file:** Create a file with `touch`, add text with `nano` (the text is "Hello EC2 S3 IAM Role"), save and exit with Ctrl+X, then Y, then Enter. Check the content with `cat` — it shows the text.
    - To upload, use `aws s3 cp` — it copies a file like the Linux `cp` command: `aws s3 cp <file> s3://<bucket-name>`. The file is small (a few KB), so it uploads immediately. Refresh the S3 console and the `index.txt` file is visible in the bucket.
    - If you do not know the S3 commands, you can ask Amazon Q — for example, "guide me on AWS CLI S3 upload, download and delete commands". Amazon Q explains different techniques for one command, like uploading to a specific path, with metadata, or with specific storage classes (covered in upcoming lectures).
  - **Step 8 — Download a file:** Create a directory with `mkdir my-new-folder`, enter it with `cd`, then download with `aws s3 cp s3://<bucket-name>/index.txt .` — the `.` means download into the current folder. Running `ls` shows `index.txt` is there.
    - Amazon Q also explains how to download multiple files and directories; the instructor skips that for now.
  - **Step 9 — Delete a file:** Use `aws s3 rm` to delete. A handy tip: press the **up arrow key** on the keyboard to bring back an older command, then edit it — for example, change `cp` to `rm`. After deleting, refresh the S3 console and the file is gone.
  - This is the whole idea: the EC2 instance accessed S3 with **no access keys stored on it** — only through the IAM role and its temporary credentials.

**Important things to remember:**
- Test a policy in the IAM Policy Simulator before using it in real work — it shows Allowed or Denied for each action.
- "Implicitly denied — no matching statements" means no policy allows that action.
- Never put access keys on an EC2 instance — use an IAM role instead.
- Role workflow: create policy → create role (choose EC2 as the trusted service) → attach role to the instance (Actions → Security → Modify IAM role).
- Verify the role with `aws sts get-caller-identity` — it shows the assumed role name and ID.
- Port 443 (HTTPS) must be open inbound and outbound for the instance to talk to AWS.
- Useful CLI commands: `aws s3 ls` (list buckets), `aws s3 cp <file> s3://<bucket>` (upload), `aws s3 cp s3://<bucket>/<file> .` (download), `aws s3 rm s3://<bucket>/<file>` (delete).
- Amazon Q can guide you on AWS CLI commands for S3 upload, download, and delete.

**Example:** The dev-user is tested in the Policy Simulator for S3 PutObject — result: implicitly denied, because its only policy lets it change its own password. Then the EC2 instance, with the EC2S3 Limited Access role attached, runs `aws s3 ls` and sees the `digiskills-s3-role-test` bucket, uploads an `index.txt` file containing "Hello EC2 S3 IAM Role", downloads it back, and deletes it — all without any access keys on the instance.

---

## 36. IAM Security Best Practices
**Duration:** 00:07:14 | **Video:** https://www.youtube.com/watch?v=Mn8FoxogTuU

**What this video is about:** Seven IAM best practices to keep an AWS account secure: MFA, least privilege, protecting the root account, using groups, access key hygiene, CloudTrail, and using roles for AWS services.

**Key Points:**
- **1. Enable MFA (Multi-Factor Authentication).**
  - MFA was enabled for the root user when the AWS account was created, and for an IAM user in the last lecture. Always keep MFA enabled on every user.
  - If your username and password are compromised, MFA stops the account from being totally compromised and gives you time to rotate your password.
  - Enable MFA on the root user and on all IAM users, and try not to use the root user often.
- **2. Least Privilege.**
  - The **principle of least privilege** says: give a user only the permissions they actually need — nothing extra.
  - Example from the video: a user originally needed only S3 access, but an admin attached a broad policy, so the user also got DynamoDB and EC2 access. Now the user can change things they do not understand, which can create problems for the business or the customer.
  - If you follow least privilege, you create a proper policy (or use an AWS managed policy) that gives only S3-specific access.
  - Always start from **zero**: first ask what access the user needs — for example, first S3 GetObject, then listing objects, then uploading objects — and add permissions one by one, increasing step by step, so you never assign extra, unnecessary permissions.
- **3. Protect the root account.**
  - Do not use the root account for daily work. The root account has access to everything in AWS, and if it is compromised you cannot lock or stop it the same way.
  - Instead, give an IAM user admin access and use AWS through that IAM user. If that IAM user is compromised or hacked, you can simply **delete the IAM user** — but you cannot delete a root account.
  - Enable MFA on the root account, and use the root account only for billing or account tasks that only the root account can do.
- **4. Use groups, not users.**
  - Even if you have only one, two, or three users, do not attach policies directly to users. Follow the best practice: create a group for each department or requirement, add users to the group, and attach policies to the group.
  - If you start attaching policies directly to users, things slowly become complex over time. With groups, you can easily add or delete users and change the group's policies when needed. Managing users and policies through groups is much easier.
- **5. Access key hygiene.**
  - **Rotate your access keys every 90 days** — or follow your compliance requirement if it says something different, for example 30 days or 15 days.
  - Never upload your access key and secret access key to public repositories or codebases like GitHub. Anyone who can see your repository can use your keys and indirectly use your AWS account.
  - Always check the **last used** data — when was a user or key last used — and confirm whether that matches your work.
  - AWS encourages you to use **roles** instead of access keys, because access keys must be rotated manually, while roles give you temporary credentials that you can use easily and revoke when the need is over.
- **6. Enable CloudTrail.**
  - CloudTrail is covered in detail in upcoming lectures, but overall it is a **centralized logging location** where your AWS logs are generated and stored.
  - In a customer or professional environment, enable logging so you know what changed, when, and where. If a problem happens, you can read the logs and trace it back to the root cause.
- **7. Use IAM roles for AWS services.**
  - Use IAM roles because they use STS, which gives you **short-lived, temporary credentials**. With roles you do not have the problems of access keys, and you can give access to your resources and entities for a short period of time — then revoke it after the need is fulfilled.

**Important things to remember:**
- The seven best practices: (1) enable MFA, (2) least privilege, (3) protect the root account, (4) use groups not users, (5) access key hygiene, (6) enable CloudTrail, (7) use IAM roles for AWS services.
- Start from zero permissions and add only what is needed — never give a broad policy by default.
- The root account cannot be deleted; a compromised IAM user can be deleted. Use the root only for billing and root-only tasks.
- Rotate access keys every 90 days; never put them in GitHub or any public code.
- Check "last used" data for users and keys.
- CloudTrail = centralized logging of who changed what, when, and where.

**Example:** A user needed only S3 access, but got a broad policy that also gave DynamoDB and EC2 access — a least-privilege violation. The fix: give only S3-specific permissions, starting from zero and adding GetObject, then List, then Upload, one by one.

---

---

## 37. Building a Career in Cloud Computing - Part II

**Duration:** 00:08:56 | **Video:** https://www.youtube.com/watch?v=KOwhy9XjjrQ

**What this video is about:** How to use the skills from this course to earn on freelance platforms like Upwork and Fiverr — what jobs to bid on and what projects and gigs to offer.

**Key Points:**
- After this course you will have skills in AWS, EC2, Linux, CI/CD and Docker, and you can use all of them on Upwork and Fiverr.
- On Upwork, searching "AWS" shows real client jobs such as AWS DevOps Engineer (needs AWS, CI/CD, Docker and CI/CD pipelines), Amazon S3 setup, and Linux Administrator (needs Amazon Web Services, EC2 instances and Linux system administration).
- You are not limited to AWS-only jobs. Because the course also teaches Linux, you can bid on Linux and system administration jobs too — the Linux Administrator job is a good example, since it asks for EC2 and Linux skills that this course provides.
- If you already have web development or mobile development experience, do not leave it behind. Cloud computing expands your existing skill. A full stack engineer with AWS experience is in demand: a client who earlier needed two different people — one to develop the website and one to deploy it — can hire just you if you can do both. That gives you a clear advantage over others.
- You can also offer troubleshooting as a service. AWS feels difficult and overwhelming to a business user or a non-technical person, but after this course it becomes easy for you, so debugging and fixing problems in the cloud is a valuable service.
- Other services you can offer on Upwork: service setup, account management, setting up an account for production with best practices, database setup on AWS or any cloud provider, and cloud configuration for applications (developing plus deploying).
- On Fiverr, searching "AWS services" shows gigs like "I will fix and manage your AWS cloud as your expert." Even a client using one server, one storage and one S3 bucket finds cloud management difficult, so you can turn their business requirements into technical requirements and win the client.
- You can create a gig to set up a client's AWS account (or any cloud provider) following best practices and manage it till production, even for a client who has no cloud provider at all.
- With some practical experience you can also offer auditing: test a client's current infrastructure, find bottlenecks and throttling issues, and guide them on how to optimise it. Auditing needs real hands-on experience first.
- Deployment and migration is another big service. Many customers move from a small hosting provider to a cloud provider when their users grow. With Linux and EC2 skills you can migrate their applications from a small host to a good cloud provider.
- The repeating pattern of work is: develop with AWS services, set up and manage AWS accounts, and build, optimise and fix infrastructure. You can also introduce a client who has no idea what cloud is to cloud computing, set up their account and applications, and manage their infrastructure.

**Important things to remember:**
- The same course skills open three kinds of work: AWS jobs, Linux/system admin jobs, and full stack + deployment jobs.
- Combining development with deployment is your biggest advantage — one person doing both jobs.
- Troubleshooting, account setup, database setup, auditing, deployment and migration are all sellable services, not just job titles.
- Auditing and optimisation gigs need practical experience first; start with setup, fix and manage gigs.
- Upcoming lectures will show how to deploy websites on EC2 instances and host static websites on S3.

---

## 38. Amazon S3 Fundamentals Part I

**Duration:** 00:10:01 | **Video:** https://www.youtube.com/watch?v=NbcN2ud-7M8

**What this video is about:** What Amazon S3 is, how it is different from the other AWS storage types (EBS and EFS), and the basic rules of buckets and objects.

**Key Points:**
- AWS provides three types of storage. First is EBS (Elastic Block Storage). Block storage works like a disk at the disk level — to use EBS you must attach it to a server. Its best point is low latency.
- Second is EFS (Elastic File Storage). File storage copies a file hierarchy, like the folders and files on your own computer, with folders inside folders. EFS can be shared with different servers: a file added by one server can be accessed by the other servers attached to it.
- Third is object storage, S3 (Simple Storage Service). S3 is a flat key-value store — there is no file hierarchy at all. You access it easily over the internet through HTTP or HTTPS, and AWS promises it is unlimited in scale: you can store as much data as you want and S3 storage never runs out.
- An object is a self-contained unit made of three parts: data, metadata and a key. Data is the actual content of the file — the words or characters inside it. Metadata is information about the data, such as the file type, its size, where it is stored and its checksum. The key is a unique identifier — the name you use to access that object.
- A bucket is a container where your objects are stored. It is the top-level organisation unit in S3.
- Bucket naming rules: the bucket name must be globally unique, and you must confirm the region first, because once a bucket is created in a region you cannot move it to another region — you would have to delete the bucket, move the data, and create a new bucket in the new region.
- By default an account can create about 100 buckets, and this number can be increased by requesting AWS.
- The name must be globally unique because a bucket is accessed over HTTP, like a domain name — facebook.com and google.com are unique, and in the same way two buckets cannot have the same name, because in the backend different public URLs resolve to the bucket.
- The S3 URL structure is: protocol (https), then the bucket name, then `.s3`, then the region (for example `ap-south-1` for Mumbai), then `amazonaws.com`, and at the end the object key. For example, a bucket named `digiskills-course-assets` in ap-south-1 gives a URL like `https://digiskills-course-assets.s3.ap-south-1.amazonaws.com/images/logo.png`.
- The slash in `images/logo.png` does not mean a folder. S3 is flat storage with no real folders, so `images/logo.png` is the complete object key — the slash is just part of the key. You can create folders in the console, but they are not real folders; they only become part of the object key.
- S3 can store an unlimited number of objects, and a single object can be up to 5 TB in size.
- Multipart upload: if a single file is larger than 100 MB, AWS uploads it through multipart upload. The file is divided into different chunks, the chunks upload at the same time in parallel, and when all chunks are uploaded S3 joins them back into the original file by itself.
- S3 compared with traditional storage (EBS and EFS): EBS and EFS must be attached to a server before you can use them, but S3 can be accessed directly over HTTP without attaching it to any server. EBS and EFS have a file hierarchy, S3 has a flat namespace where slashes are part of the object key. EBS and EFS have a storage limit (for example 100 GB, 500 GB or 1 TB), while S3 is unlimited. In EBS and EFS you can edit a file partly, but in S3 you cannot do partial editing — to change an uploaded file you must upload the whole file again. EBS and EFS are not accessible from the internet by default, but S3 is.

**Important things to remember:**
- EBS = block storage, disk-like, attached to a server, low latency. EFS = file storage, folder hierarchy, shared between servers. S3 = object storage, flat key-value store, accessed over HTTP/HTTPS, unlimited scale.
- An object = data + metadata + key.
- Bucket names must be globally unique, and a bucket cannot be moved to another region after creation.
- Default limit is about 100 buckets per account (can be increased on request); a single object can be up to 5 TB.
- There are no real folders in S3 — a "folder" is only a prefix in the object key.
- Multipart upload splits files over 100 MB into parallel chunks and rejoins them automatically.
- S3 does not support partial editing of an object; you re-upload the whole file.

---

## 39. Amazon S3 Fundamentals Part II

**Duration:** 00:09:51 | **Video:** https://www.youtube.com/watch?v=ZSkUgbPQqX8

**What this video is about:** The three parts of an S3 object in more detail, S3 durability and availability, pre-signed URLs, and the main use cases of S3.

**Key Points:**
- The three parts of an object are data, metadata and keys. Data is the content of the file you upload — words, images or anything inside the file. Metadata is information about the data, such as the file format, its size in bytes, kilobytes or megabytes, and similar details for images and videos.
- A key is a unique identifier through which you access the object in S3. For example, if you upload `resume.doc`, the key is `resume.doc`. But if you create a folder and upload the file inside it, the folder becomes part of the key — a file `resume.doc` inside a folder named `resumes` has the full object key `resumes/resume.doc`.
- There are two types of object metadata. System metadata is information about the file itself — its size, its format, when it was created and when it was last modified. For example, if you created a file on 1st June and last edited it on 10th June, both dates are in its metadata.
- User-defined metadata is made of tags you attach to your objects. Tags are very useful for cost allocation, environment and object management. For example, you can tag objects with `environment = production`, `environment = dev`, `department = development` or `department = HR`, so you can organise objects that are scattered across S3.
- Durability means: will your file still exist when you need it? AWS promises S3 is 99.999999999% durable — eleven 9s. That means if you upload almost 10 million documents, you can expect to lose one document every 10 years. So your object will not be lost or deleted; it will always be readily available when you need it.
- AWS achieves this durability by replicating your object across different machines and different facilities in the backend. If the object is not available in facility A, AWS fetches it for you from facility B or C. All of this is configured by default — you do not need to configure anything.
- Durability vs availability: durability asks "does the data still exist?" — can you download it when you need it. Availability asks "can you access it right now?" It is possible that your data exists but you cannot access it at that moment. You need to consider both.
- AWS promises 99.99% availability for S3, which means less than 53 minutes of downtime per year. S3 may be down for less than 53 minutes in a whole year, or it may be available all year round.
- Pre-signed URLs are S3 object URLs with a cryptographic signature and an expiry time. Suppose you upload a confidential file and want to share it with a third person — you cannot give them access to your whole bucket. Instead, you pick the file, create a pre-signed URL for it, and share that link. You can set a specific expiry time, for example one hour: the third person can access the object for one hour, and after one hour the link stops working. Your private bucket and private objects stay private.
- S3 use cases shown in the video: static website hosting — you can host your static website on S3 at very low cost compared to other solutions, and for proper production work you can attach it to CloudFront (AWS CDN) so the website is shared through different edge locations for lower latency. Backups and data lakes — backups of EBS and RDS databases are kept in S3, so S3 works as a backup drive because of its unlimited size and capacity. A data lake is an advanced concept: a repository where you place a large amount of data and then run different transformations and pipelines on it. App storage — social media applications store their images and videos in S3. (The transcript cuts off mid-sentence at the end of this last point.)

**Important things to remember:**
- Object = data + metadata + key; a folder name becomes part of the key (e.g. `resumes/resume.doc`).
- System metadata is set by AWS (size, format, created and last-modified dates); user-defined metadata is your own key-value tags (e.g. `environment = production`).
- Durability = 99.999999999% (eleven 9s) — about 1 object lost per 10 million objects in 10 years, achieved by replication across facilities.
- Availability = 99.99% — less than 53 minutes downtime per year.
- Durability and availability are different things: data can exist but still be temporarily unreachable.
- A pre-signed URL gives temporary, signed access to one private object without opening the whole bucket — set an expiry time (e.g. 1 hour).
- Main S3 use cases: static website hosting (with CloudFront for production), backups, data lakes, and app storage for images and videos.

---

## 40. S3 Buckets and Objects Management Part I

**Duration:** 00:12:51 | **Video:** https://www.youtube.com/watch?v=_SUGYv0YFdY

**What this video is about:** Bucket naming rules in detail, choosing a region, public access settings, versioning, encryption and bucket tags.

**Key Points:**
- Object/bucket naming rules: the bucket name has to be globally unique. Because you access the bucket through public HTTP, every link must be unique on the internet, like every domain must be unique — if the name is already taken, AWS will not let you create the bucket.
- The name must be between 3 and 63 characters long. Keep names meaningful — include your organisation name, app name, purpose or version — so that a third person can understand what the bucket is for just by reading its name.
- Every name must be in lowercase, with no uppercase letters and no special characters. No IP-style names either: you cannot write a name that looks like an IP address, because of backend routing tables and DNS queries, so AWS blocks IP-style names.
- Bucket names are permanent — once you create a bucket name you cannot edit or rename it.
- The public URL shows why the name must be unique: it starts with the protocol (HTTPS), then the bucket name, then a dot, then `s3` (the resource), then a dot, then the region identifier — for example `ap-south-1` for Mumbai, `eu-central-1` for Frankfurt, or `us-east-1` for US East. So the bucket name plus the region make a globally unique public URL.
- Recommended naming pattern: organisation name + purpose + environment. Good example: `digiskills-production-video-assets`. Bad examples: `backup`, `myapp`, `test`, `test1`, `test2` — they may already be taken, and you cannot tell what the bucket is for. Follow your company or corporation's naming policies where they exist.
- Regional placement is a permanent decision: the bucket always stays in the region you choose. Pick the region nearest to your application and its users — US regions for a US app, Europe regions for a European app. For Pakistan, check which region is nearest to Pakistan. A bucket far from its audience causes delay and latency problems.
- Also consider data residency requirements: some laws, for example in European Union countries, require your data to stay in their country or region.
- Public access: by default AWS blocks all public access on a new bucket. The four Block Public Access settings are: block public ACLs, ignore public ACLs, block public bucket policies, and restrict public buckets. AWS keeps all of them blocked by default so you do not make your bucket public by accident. You can uncheck them, but be very careful — people can download your data if you use this carelessly.
- Only disable public access blocking when you intentionally need public content, for example hosting a static website (covered practically in upcoming lectures) or public media downloads. And keep private content out of that bucket — store it in a separate bucket.
- S3 versioning is a feature that creates different versions of the same file. By default it is disabled on new buckets; you must enable it yourself. It protects you in three ways: accidental overwrite — if you upload a wrong version of an important file, the correct file becomes version 1 and the wrong file becomes version 2, so the old one is not lost; accidental delete — a deleted file is soft-deleted and you can still recover it; and ransomware recovery — if your contents are compromised or encrypted, every change creates a new version instead of replacing the file, so you can go back to a clean version.
- Encryption: since January 2023, all files uploaded to an S3 bucket are automatically encrypted at rest. Encryption means you use a cryptographic key to encrypt a file, and the file cannot be read unless you have the decryption key. AWS handles all encryption and decryption in the backend.
- The default is SSE-S3 (server-side encryption with S3-managed keys), which AWS applies by default and keeps your objects encrypted at rest. If your company has specific regulations, you can use KMS keys instead — KMS (Key Management Service) lets you create your own keys and use them to encrypt your S3 objects.
- Bucket tags are key-value pairs attached to a bucket. They help you organise buckets and objects and help with cost allocation. Tags are free and easy to add — you can add them when you create the bucket or afterwards.
- Recommended bucket tags: `environment = production / staging / development`, `team = marketing / data / HR / finance`, and `project = <project name>`. This lets you separate which bucket is production, staging or development.
- Should you create a different bucket for every environment? Remember the limit is only 100 buckets per account (it can be increased by asking AWS support), so use buckets carefully — you do not need a different bucket for every item or environment. A common mistake is creating separate buckets like `app-dev`, `app-staging` and `app-uploads` for every environment. It depends on your customer or company requirements, but for a solo developer it is usually not recommended.

**Important things to remember:**
- Bucket name rules: globally unique, 3–63 characters, lowercase only, no special characters, no IP-style names, and permanent — it cannot be renamed.
- Good naming pattern: organisation + purpose + environment (e.g. `digiskills-production-video-assets`).
- Region choice is permanent; choose the region nearest to your users and respect data residency laws.
- Block Public Access is ON by default (block public ACLs, ignore public ACLs, block public bucket policies, restrict public buckets) — only open it intentionally, e.g. for a static website, and keep private data in a separate bucket.
- Versioning is OFF by default — enable it yourself; it protects against accidental overwrite, accidental delete and ransomware.
- Since January 2023 all S3 objects are encrypted at rest by default (SSE-S3); KMS keys are the option when you need your own keys.
- Tags are free key-value pairs (environment, team, project) for organisation and cost allocation.
- Do not create a separate bucket for every environment — the 100-bucket limit makes that wasteful.

---

## 41. S3 Buckets and Objects Management Part II

**Duration:** 00:09:19 | **Video:** https://www.youtube.com/watch?v=Y6EV8aKCCyw

**What this video is about:** Upload methods (single-part vs multipart), folders and prefixes, content type, user-defined metadata, and the difference between metadata and object tags.

**Key Points:**
- There are two upload methods. Single-part upload: if your file is almost less than 100 MB, AWS S3 uploads it directly in one go. Multipart upload: if your file is more than 100 MB, AWS automatically uploads it in parts — the object is first divided into different chunks, the chunks upload in parallel at the same time, and once uploaded they join back together in S3 so the object is shown to you in its original state.
- Folders in S3 are not real folders, because S3 is a flat namespace. If you upload `images.png` into a `pictures` folder, AWS does not place it in any folder — it adds a prefix to the object key, so the key becomes `pictures/images.png`. The folder is just a part of the object key.
- Prefixes matter because prefix-based organisation gives your bucket a logical structure and sometimes operational benefits. For example, a recommended structure is `production/invoices/2025/invoice-00123.pdf` — just by looking at this key you know the invoice belongs to production, to invoices, and to the year 2025. Your application can also fetch objects more easily with proper prefixes.
- Start with simple prefixes, and as your application scales, update your prefixes according to your needs and requirements.
- Content type is a very important part of system metadata. It tells the browser how to interpret or understand the object — an HTML file is used in a different way, a CSS file in a different way, and images in a different way. If the content type of your HTML document is not correct, the browser will not display it correctly, and if the content type of an image is wrong, the downloaded image will be broken and unusable. So whenever you upload files, images, HTML documents, CSS files or videos to S3, always check their content type — if it is wrong, those objects are useless unless you re-upload them.
- User-defined metadata is custom key-value pairs that customers like you and me create ourselves. The keys must start with the prefix `x-amz-meta-`, and you write your own words after that — for example `x-amz-meta-photographer`, `x-amz-meta-client` or `x-amz-meta-project` — and then you give the values, such as the photographer's name or the project name (web application or mobile application).
- Metadata rules: values must be strings, the total metadata size must not be more than 2 KB per object, and metadata is immutable after upload — once you have set metadata and uploaded the file, you cannot change it unless you re-upload that same file.
- Metadata vs object tags — the differences: when they are set — metadata is set at upload time, while object tags can be created or updated at any time. Mutability — metadata can only be changed at upload time and is immutable after upload (you must re-upload the file to change it), but object tags can be added, changed and deleted at any time without re-uploading. Format — user-defined metadata must use the `x-amz-meta-` prefix, while object tags are simple key-value pairs with any key, for example `environment = production` or `staging`. Limits — metadata has a total size limit of 2 KB, and you can place only 10 tags per object.
- Best use case of metadata: content properties — setting properties of a specific object. Best use case of object tags: access control through IAM conditions, billing and cost allocation — you can reference tags in billing and group costs by tag, for example putting the billing cost of `environment = production` on a dashboard.
- Three major use cases of object tags: first, access control — IAM conditions, for example allow access only if the tag `confidential = true`; if a document is tagged confidential, only those documents can be accessed under that policy. Second, lifecycle rules — for example, objects tagged `environment = dev` can be moved by a lifecycle rule to a cheaper storage class such as Glacier. (The transcript cuts off here, so the third use case is not covered in the available transcript.)

**Important things to remember:**
- Under ~100 MB = single-part upload; over 100 MB = multipart upload (chunks in parallel, rejoined automatically).
- No real folders in S3 — a "folder" is only a prefix in the object key (e.g. `pictures/images.png`); use prefixes like `production/invoices/2025/` to organise.
- Always check content type on upload — a wrong content type breaks HTML pages and images in the browser.
- User-defined metadata keys start with `x-amz-meta-`, values are strings, total limit 2 KB per object, and metadata cannot be changed after upload without re-uploading.
- Metadata is set at upload time and immutable; object tags can be added, changed or deleted at any time (maximum 10 tags per object).
- Use metadata for content properties; use tags for IAM access control, lifecycle rules and cost allocation/billing.

**Example:** `production/invoices/2025/invoice-00123.pdf` — the prefixes tell you this is a production invoice from 2025, and the application can fetch all invoices for that year with one prefix.

---

## 42. S3 Buckets and Objects Management Part III

**Duration:** 00:13:07 | **Video:** https://www.youtube.com/watch?v=T2-vLx2tzgo

**What this video is about:** A practical demo in the AWS console — creating an S3 bucket, uploading objects through the console and the CLI (CloudShell), testing versioning, and creating a pre-signed URL.

**Key Points:**
- Practical goal: create an S3 bucket, upload objects (different files) through the UI and the CLI, see how different versions are shown in S3, and create a pre-signed URL at the end.
- In the AWS dashboard, search for S3 and open it to get the S3 dashboard, then click Create bucket. First verify the region — is this the region where you want to create the bucket? Remember, buckets stay in their region; you cannot just move a bucket to a different region.
- Bucket type: for this use case choose General purpose, and bucket namespace should be the default (global namespace). Then give the bucket a meaningful name — in the demo the name used is `digiskills-bucket-v1` (written as "DG Skills Bucket Version 1" in the demo) — and hope it is not already taken.
- You can also copy settings from another bucket: choose that bucket and its settings are automatically applied to the new bucket.
- Object ownership: there are two options, ACLs enabled or disabled. ACL stands for Access Control List. Previously ACLs were used a lot in S3, but now they are not used as much — access is managed through IAM policies and bucket policies instead — so keep ACLs disabled, which is also the recommended setting.
- Block Public Access: keep this enabled for now so the bucket cannot be publicly accessed. When you create a static website in a later practical, this configuration will be changed and you will see how it affects the bucket.
- Bucket Versioning: enable it here because the demo wants to show how different versions of a file are created — but by default it is always disabled.
- Tags: you can add tags to the bucket (the console shows an example), including through the API.
- Encryption: encryption at rest is already enabled in S3 — when you upload files, AWS encrypts your contents. The demo keeps the default server-side encryption SSE-S3, but there are two other options, SSE-KMS and DSSE-KMS, where you generate a key through KMS (Key Management Service) and encrypt your objects with it.
- After creating the bucket, most actions are disabled at first because there are no objects yet. You can create folders from here — for example an `images` folder — but again, S3 is a flat namespace with no real folders; the folder is just an additional part of the object key.
- Upload through the console: you can upload files or a full folder. The demo uploads an image into the `images` folder. After upload, the object details show its properties, metadata (where you can create key-value pairs), object tags, and the system-defined content type — here `image/jpeg`, which AWS picked correctly because the file was a JPEG. Check the content type carefully, because it must match the file.
- Permissions: since no specific permissions were added, the object has only the default permissions. Versions: at first there is only one version, but as you keep uploading the same file (if it is different from the previous one), new versions keep being added here — you can delete or download specific versions.
- Upload through the CLI: use AWS CloudShell, which is a Linux sandbox inside the AWS console dashboard. It gives you a very small Linux environment where you can run commands inside AWS, and AWS CLI is already installed there.
- First create a folder named `documents` in the console. In CloudShell there are two files: `100MB.bin` (a 100 MB file to test multipart upload) and `myfile.txt` (a simple text file with some content).
- Multipart upload is not different for us as users — you will not see a different UI or loading screen. AWS decides on the backend whether to use simple or multipart upload and implements it by itself; at the end you just see the file uploaded in the bucket.
- Upload the text file with `aws s3 cp myfile.txt s3://<bucket-name>/documents/` — after running it, refresh the console and the file is there. Then upload the 100 MB file with `aws s3 cp 100MB.bin s3://<bucket-name>/documents/` — the console shows a loading screen with the upload percentage and time left (in CloudShell the backend internet is fast, so it does not show for long). After refreshing, `100MB-file.bin` is also uploaded.
- Open `myfile.txt` in the console and you see the content that was written in it. Now test versioning: edit the file in CloudShell with `nano`, add a new line — "this is a new line in this file to test S3 versioning" — save with Ctrl+X, confirm with Y, then Enter to exit. Check with `cat` that the new line is added.
- Use the up-arrow key to find the earlier `aws s3 cp` command in history and run it again to upload the file a second time. Now there are two versions: the first file is 34 bytes and the current version is 86 bytes. Open it again and the new version shows up. You can also download the original file — it comes without the second line. This is how versioning protects your documents from being overwritten.
- Pre-signed URLs: go to the image in the `images` folder, open Object actions, and choose "Share with a pre-signed URL". A menu appears with information: anyone can access the object with a pre-signed URL until it expires, even if the bucket and object are private — so you can share private objects with a third person using a pre-signed URL until it expires.
- In the demo the expiry is set to only 2 minutes, to test whether the URL works after expiry. Copy the pre-signed URL, open it in a private browser window, and the image is accessible. Wait two minutes, refresh the link, and the image no longer displays — instead you get an XML error page with "Access Denied" and "Request has expired". (The transcript cuts off mid-sentence at the end of this explanation.)

**Important things to remember:**
- Bucket creation checklist: confirm the region first, choose General purpose type, give a meaningful globally unique name, keep ACLs disabled, keep Block Public Access enabled (unless hosting a public website), enable versioning only if you need it, and keep the default SSE-S3 encryption.
- ACLs are old-style; modern S3 access control uses IAM policies and bucket policies.
- CloudShell is a small Linux environment inside the AWS console with AWS CLI already installed.
- Upload with the CLI: `aws s3 cp <local-file> s3://<bucket-name>/<folder>/`.
- Multipart upload happens automatically on the backend for large files — you see no different screen.
- Versioning test: edit a file, re-upload it with the same key, and S3 keeps both versions (e.g. 34 bytes old version, 86 bytes new version) — you can download any old version.
- A pre-signed URL lets anyone access a private object until it expires; after expiry it gives Access Denied ("Request has expired").

**Example:** `aws s3 cp myfile.txt s3://digiskills-bucket-v1/documents/` uploads a file to the `documents` prefix; after editing and re-uploading the same file, the bucket holds two versions (34 bytes and 86 bytes) and the original can still be downloaded.

---

## 43. S3 Storage Classes Part I

**Duration:** 00:08:14 | **Video:** https://www.youtube.com/watch?v=JcuhAKirNtI

**What this video is about:** Why S3 has different storage classes, and the first five of them: Standard, Intelligent-Tiering, Standard-IA, One Zone-IA and Glacier Instant Retrieval.

**Key Points:**
- The core problem: not every object in S3 is accessed frequently. Some objects are accessed every day, some every week, some every month or once a year. So AWS created storage classes to separate frequent, occasional and rare access.
- The challenge is deciding which object goes where: a frequently needed object goes in a fast class, a rarely needed object goes in a slower class. Changing storage classes is a trade-off — a slower storage class gives you lower storage cost, but you must follow specific rules and pay a per-object retrieval fee (a per-GB retrieval fee, different for each storage class). There is also a minimum storage duration, and sometimes you must accept reduced redundancy.
- S3 Standard is the first storage class. When you create a bucket, Standard is selected by default. It is for frequently accessed data. Its storage cost is the highest compared to the other storage classes, there is no retrieval cost, retrieval is instant with no waiting time, and your objects are replicated across multiple Availability Zones (multi-AZ redundancy).
- S3 Intelligent-Tiering is for when you do not know the access pattern of your objects — you do not know which object is frequently accessed and which is rarely accessed. Intelligent-Tiering itself monitors how many times your objects are accessed and what their access pattern is. If your objects are not accessed for 30 days, it moves them to the Infrequent Access tier by itself. There is no specific retrieval fee when your objects transition, but you do pay a monitoring fee to AWS. One extra rule: small objects under 128 KB are not transitioned by Intelligent-Tiering.
- S3 Standard-IA (Infrequent Access) is for rarely accessed data that still needs immediate retrieval. Your objects are not accessed frequently, but when you need them, you need them retrieved immediately. Compared to Standard, its storage cost is a little lower, but you pay a per-GB retrieval fee. Minimum storage duration is 30 days — if you retrieve the object before that, you still pay the retrieval fee. Minimum billable size is 128 KB. Standard-IA is multi-AZ, meaning your objects are replicated across multiple Availability Zones.
- S3 One Zone-IA is almost the same as Standard-IA, with one major difference: Standard-IA is multi-AZ, but in One Zone-IA your objects live in only one Availability Zone. Before using it, you must confirm whether your objects can be recreated or not. If your objects are critical and losing the data would be a problem for you, do not use One Zone-IA. Otherwise it is exactly similar to Standard-IA.
- S3 Glacier Instant Retrieval is an archive storage class. Archive means you place data in it that you do not use very much — for example, if your object has not been accessed for more than 180 days, you can consider Glacier Instant Retrieval. Like Standard S3 it has eleven 9s of durability, minimum retention is 90 days, and minimum billable size is 128 KB. It fits cases like medical images of patients that have not been used for around 3 months — you place them in Glacier Instant Retrieval, and when an audit comes or you need to check your system, you can still retrieve them instantly for compliance reasons. Financial records are another example.
- Common mistakes in choosing a storage class: using Standard-IA for short-lived data — if you have not used data for more than 30 days, do not just move it to Standard-IA instead of deleting it; if you are sure you will never use the data again, delete the object. Putting critical primary data in One Zone-IA — One Zone-IA has no multiple Availability Zones, so if that Availability Zone fails for some reason, your data can be lost. Using Standard for old untouched data — if your data has not been accessed for many months and is still in Standard, you pay a very high cost; move it to the right storage class so you pay less. Using Intelligent-Tiering for small files — Intelligent-Tiering does not transition objects under 128 KB, so if you have many small files, create lifecycle rules instead; if your objects are larger than 128 KB, you can choose Intelligent-Tiering.
- Remember: whenever you create an S3 bucket, AWS itself selects the Standard storage class by default in the backend, and afterwards you choose the class you need.

**Important things to remember:**
- Storage classes exist because not all data is accessed equally often — frequent data in fast classes, rare data in cheap slow classes.
- S3 Standard: default, frequent access, highest storage cost, no retrieval fee, instant retrieval, multi-AZ.
- Intelligent-Tiering: for unknown access patterns; moves objects to Infrequent Access automatically after 30 days of no access; no retrieval fee, but a monitoring fee; does not move objects under 128 KB.
- Standard-IA: rare access but instant retrieval when needed; lower storage cost, per-GB retrieval fee, 30-day minimum duration, 128 KB minimum billable size, multi-AZ.
- One Zone-IA: same as Standard-IA but stored in a single Availability Zone — only for data you can recreate; never for critical primary data.
- Glacier Instant Retrieval: archive class for data not accessed for 180+ days but needed instantly (medical images, financial records); 90-day minimum retention, 128 KB minimum billable size, eleven 9s durability.
- Trade-off of cheaper classes: lower storage cost, but retrieval fees, minimum durations and sometimes reduced redundancy.
- Mistakes to avoid: Standard-IA for data you should delete, One Zone-IA for critical data, Standard for old untouched data, Intelligent-Tiering for many small files.

**Example:** Patient medical images unused for 3 months go to Glacier Instant Retrieval — they stay archived at low cost, but can be retrieved instantly when an audit needs them.

---

## 44. S3 Storage Classes Part II

**Duration:** 00:07:38 | **Video:** https://www.youtube.com/watch?v=5EG5S8bJaP4

**What this video is about:** The last two storage classes — Glacier Flexible Retrieval and Glacier Deep Archive — plus a comparison of all seven classes and a decision framework for choosing one.

**Key Points:**
- The last two storage classes are the other two types of Glacier, like Glacier Instant Retrieval. First is S3 Glacier Flexible Retrieval. It is for archive data that you access twice a year, where you can accept a delay in retrieval instead of instant retrieval.
- Glacier Flexible Retrieval has three retrieval options: Expedited (1 to 5 minutes), Standard (3 to 5 hours) and Bulk (5 to 12 hours). Like the previous Glacier class, it has a 90-day retention period and a 128 KB minimum billable size, and it is a multi-AZ storage class. It is for archived data you may use for compliance or audits in the near future, where a delay is acceptable.
- Last is S3 Glacier Deep Archive — the lowest-cost storage in AWS. It is for decade-long retention: objects you want to store for 5, 10 or 20 years. It is designed for data you almost never access — data you need only after 5 or 10 years for an audit, compliance or financial records, used once a year or twice a year at most. That is why it gives the lowest cost.
- Deep Archive is used to retain legal or financial records, and hospitals can use it for medical records as well. It has no Expedited option like the other classes: Standard retrieval takes up to 12 hours and Bulk retrieval takes up to 48 hours. Minimum duration is 180 days and minimum billable size is 128 KB, and it is also a multi-AZ storage class.
- Overall comparison table: the seven classes are Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant Retrieval, Glacier Flexible Retrieval and Glacier Deep Archive. They differ in access pattern, storage cost, retrieval time, minimum duration and whether they are supported by multi-AZ or not.
- Storage class decision framework — first question: how often is the data accessed? If the data is accessed frequently, for example three times a week, use the Standard storage class. If you access it rarely, ask: do you need it in seconds? If yes, use Standard-IA. If it is accessed quarterly and you can wait a little, but it is rare and you still need instant access, use Glacier Instant Retrieval. If you do not know how your data is accessed, default to Intelligent-Tiering, which checks the objects itself and decides the pattern.
- Second question: are your objects recreatable? If their access is rare and you can recreate them — they are not that critical and you can accept data loss — then you can use One Zone-IA. If your data is accessed yearly and you can wait a few hours, choose Glacier Flexible Retrieval. If your data is almost never used and a 12-hour wait is acceptable, use Glacier Deep Archive.
- Before deciding anything, you must decide two things: how frequently the data is accessed, and how long you can wait for retrieval — and whether the data fits the minimum duration.
- Sometimes you move data to a different storage class when you should have deleted it. If you delete data in less than 30 days, you may have to pay the 30-day retention fee mentioned by AWS for Standard-IA — so if the data must be deleted in less than 30 days, keep it in Standard and then delete it. If it must be deleted in less than 90 days, avoid Glacier Instant Retrieval and Flexible Retrieval. And if your data is not retained for more than 180 days, never use Glacier Deep Archive.
- Small objects under 128 KB in large volumes cost differently: if your object is less than 128 KB, you still pay for at least 128 KB — for example, a 10 KB object is still billed as a 128 KB object in the different storage classes. Keep this in mind before deciding anything.
- Do you have to move objects between storage classes manually? No — lifecycle policies automate the transitions. You write the rules and regulations, and AWS S3 checks them every day in the backend and moves your objects to different classes according to your rules. For example, a simple rule: on day 1 you stay in Standard, after day 30 you move to Standard-IA, after day 90 you move to Glacier Flexible Retrieval, after day 365 you move to Glacier Deep Archive, and if you only need compliance retention for three years, after three years your lifecycle policy can auto-delete the data for you.

**Important things to remember:**
- Glacier Flexible Retrieval: archive data accessed about twice a year, delay acceptable; Expedited 1–5 minutes, Standard 3–5 hours, Bulk 5–12 hours; 90-day minimum, 128 KB minimum, multi-AZ.
- Glacier Deep Archive: the cheapest storage in AWS; for 5–20 year retention of data almost never accessed (legal/financial/medical records); Standard retrieval up to 12 hours, Bulk up to 48 hours, no Expedited option; 180-day minimum, 128 KB minimum, multi-AZ.
- Decision framework: frequent access → Standard; rare + need in seconds → Standard-IA; rare + quarterly + instant → Glacier Instant Retrieval; unknown pattern → Intelligent-Tiering; rare + recreatable → One Zone-IA; yearly + can wait hours → Glacier Flexible Retrieval; almost never + can wait 12 hours → Glacier Deep Archive.
- Do not move data to a cheaper class if you will delete it before the minimum duration — you still pay the retention fee (30 days for Standard-IA, 90 days for Glacier, 180 days for Deep Archive).
- Objects smaller than 128 KB are still billed as 128 KB in the cheaper classes.
- You do not move objects manually — lifecycle policies automate the transitions (e.g. Standard → Standard-IA after 30 days → Glacier Flexible after 90 days → Deep Archive after 365 days → auto-delete after 3 years).

**Example:** A lifecycle rule moves objects from Standard on day 1 to Standard-IA after 30 days, to Glacier Flexible Retrieval after 90 days, to Glacier Deep Archive after 365 days, and auto-deletes them after 3 years if only compliance retention is needed.

---

## 45. S3 Lifecycle Policies and Versioning Part I

**Duration:** 00:06:53 | **Video:** https://www.youtube.com/watch?v=8IJawjujGS8

**What this video is about:** Lifecycle policies in detail — the two actions (transition and expiration), the rules for moving objects down through storage classes, and how to delete useless data automatically.

**Key Points:**
- What problem do lifecycle policies solve? If you have 100,000 objects and no automation, how would you transfer them to different storage classes — first to Standard-IA, then to Glacier Flexible Retrieval, then to Glacier Deep Archive? Would you have to change every object one at a time manually? The answer is no — AWS provides lifecycle policies for that.
- Common waste patterns: three-year-old logs still sitting in the Standard storage class; completed project files you no longer need, still in Standard; test data created during a project that you do not need after the project ends — all of these cost a lot in the Standard class.
- A lifecycle policy has two different types of actions. The first is the transition action: you define that an object should move from its source storage class to a different cheaper storage class after a number of days — for example, transition objects from Standard to Standard-IA. The second is the expiration action: you can permanently delete your objects after a number of days — for example, if your object has been in Deep Archive for more than three years, delete it after three years. So with lifecycle policies you can create, move, archive and then delete.
- Transition rules: on day 0 your object is always in the Standard storage class when you create the bucket. After day 30 you can change to Standard-IA, after day 90 to Glacier Flexible Retrieval, after day 365 to Deep Archive, and so on — you can keep it in Deep Archive and also auto-delete it after, for example, three years.
- You can only move downwards: you can transfer an object from Standard to Deep Archive, Glacier Retrieval or Standard-IA, but not in reverse — if your object is in Deep Archive, you cannot use lifecycle policies to move it back to Standard or any upper storage class. It always goes down to lower storage classes.
- Every storage class has its own minimum transition days, and you must follow the specific rules for each class — you cannot configure everything the way you like.
- Expiration rules — automatic deletion: why would you delete your objects automatically? For example, application logs you used till day 7 and do not need after that — you should delete them. Other cases: testing and staging data, compliance data, and useless data you do not need any more. You can delete those objects because if they stay in storage, whatever the storage class, they cost you.
- Example of why expiration matters: suppose some objects have an expiration of 90 days and your data is 90 GB. If you do not use expiration, after one year or one month your data can grow from 90 GB to 300 or 400 GB, depending on how fast you store data. So deletion is not always a bad thing — you should remove useless data from your storage from time to time.
- Special case: incomplete multipart uploads. When S3 divides a bigger object into small chunks and uploads them in parallel, sometimes those uploads fail — some parts get uploaded to S3 and some parts fail. In that case you can specifically set a rule to auto-delete the failed multipart uploads after a number of days, for example after 90 days.
- While creating lifecycle policies, remember: a lifecycle policy runs once per day. And there are minimum days for every storage class.
- The number of days is counted from when your objects were uploaded, not from when the lifecycle policy was created. If your lifecycle policy is implemented after 90 days of uploading an object, then on that 90th day your lifecycle policy can transition your objects — keep that in mind while creating a lifecycle policy.
- By using tags, you can avoid problems: tags help you organise your objects and data, so through tags and prefixes you can transition, enable or filter which objects a lifecycle rule applies to.
- Again, there is no upgrade path — lifecycle transitions only move objects to cheaper (lower) storage classes, never back up.

**Important things to remember:**
- Lifecycle policies automate moving 100,000+ objects between storage classes — no manual work per object.
- Two actions: transition (move to a cheaper class after N days) and expiration (permanently delete after N days).
- Typical path: day 0 Standard → day 30 Standard-IA → day 90 Glacier Flexible Retrieval → day 365 Deep Archive → auto-delete after 3 years.
- Transitions only go downwards — Deep Archive cannot be moved back to Standard by a lifecycle policy.
- Each storage class has its own minimum transition days; respect them.
- Use expiration for logs (e.g. delete after 7 days), test/staging data and useless data — otherwise storage keeps growing (90 GB can become 300–400 GB).
- Lifecycle rules can also auto-delete incomplete multipart uploads (e.g. after 90 days).
- The policy runs once per day, and the day count starts from the object's upload date, not the policy creation date.
- Use tags and prefixes to control which objects a lifecycle rule applies to.

**Example:** Application logs needed for 7 days get an expiration rule that deletes them after day 7; three-year-old logs still in Standard are the classic waste a lifecycle policy fixes.

---

## 46. S3 Lifecycle Policies and Versioning Part II

**Duration:** 00:08:56 | **Video:** https://www.youtube.com/watch?v=yAYx3LqvQDg

**What this video is about:** How versioning works in S3 — current vs non-current versions, delete markers, MFA Delete, Object Lock, and S3 Replication.

**Key Points:**
- When you upload the same object again in a versioned bucket, a new version is created. The latest upload becomes the **current version**, and all older versions become **non-current versions**. Every version has its own unique version ID.
- Lifecycle rules can also apply to non-current versions. If you do not want to delete old versions yet, you can move them to a cheaper storage class as a backup — for example, move a non-current version to a lower-cost class after 30 or 50 days.
- Lifecycle rules have three kinds of actions for versioned objects: **transition** (move to another storage class), **permanent delete**, and **delete markers**.
- When you delete an object in a versioned bucket, it is not deleted permanently on the first delete. A **delete marker** is placed on it — this is a soft delete. You can still recover the object if the delete was accidental. To delete it permanently, you must specify the version ID of the version you want to remove.
- How versions stack: for example, report.pdf has v1, v2, v3, and then a delete marker is added. If the current version v4 is wrong and you delete it, a delete marker is placed on it; v4 is not permanently deleted. If you then permanently delete v4 using its version ID, the latest non-current version becomes the current version again.
- **MFA Delete** (Multi-Factor Authentication Delete) is a legacy feature that adds an extra layer of protection against accidental deletes. To delete an object, you must provide an MFA code from your MFA device. It can only be enabled through the AWS CLI or SDK — there is no option for it in the console. It is useful for compliance requirements.
- **S3 Object Lock** (the video calls it "Object Log", but the correct name is Object Lock) is WORM protection — **Write Once Read Many**. Once you upload an object, you can read it many times but you cannot delete or overwrite it during the retention period. It has two modes:
  - **Governance mode:** some specific users (for example, root or assigned users) can change the lock settings.
  - **Compliance mode:** no one can delete or change the object until the retention period ends.
- There are two retention mechanisms: a **retention period** (a set number of days or years during which data cannot be changed or deleted) and a **Legal Hold** (an indefinite lock that stays until a specific user removes it).
- **S3 Replication:** S3 is a regional resource — you cannot move a bucket to another region. Replication copies your data from one bucket to another, either in the same region or in a different region. Use cases include serving a global application, following compliance rules (for example, EU data rules), and moving data to required regions.
- Existing objects do not replicate automatically — you must use **S3 Batch Operations** to replicate objects that were already in the bucket. You can choose different storage classes for the destination bucket. Delete markers in the source bucket are not replicated, to protect against accidental deletes.

**Important things to remember:**
- Latest version = current version; all older versions = non-current versions.
- First delete in a versioned bucket = delete marker (soft delete), not permanent deletion. Permanent delete needs the version ID.
- MFA Delete can only be enabled via CLI/SDK, not the console, and it requires versioning to be enabled.
- Object Lock = WORM: write once, read many. Governance mode allows some users to change the lock; compliance mode allows no changes until the retention period ends.
- S3 buckets cannot be moved between regions — use replication instead.
- Exam point: versioning protects against accidental deletes, lifecycle rules control cost, and replication copies data across buckets/regions.

---

## 47. S3 Lifecycle Policies and Versioning Part III

**Duration:** 00:14:32 | **Video:** https://www.youtube.com/watch?v=wsv7OGMuKNg

**What this video is about:** A hands-on practical: changing a single file's storage class, creating a lifecycle rule in the console, and enabling MFA Delete with the AWS CLI.

**Key Points:**
- You can change a single file's storage class manually: click the file, go to Actions → Edit storage class, choose the new class (the console shows a short description of each class, its Availability Zones, minimum storage duration, and object size limits), then save changes.
- But if you have hundreds or thousands of objects, you cannot change them one by one — you need an automated way, which is a **lifecycle rule**. Go to the bucket's **Management** tab → **Lifecycle configuration** → Create lifecycle rule.
- Give the rule a meaningful, descriptive name, for example "Old Objects" — you can name it after your project or what the rule is for.
- **Choose a rule scope:** you can apply the rule to all objects in the bucket, or target a specific folder/prefix (for example, a "documents" or "images" folder). For the example, the rule applies to all objects, and you must acknowledge the warning that the rule will apply to every object in the bucket.
- The rule actions are:
  - **Transition current versions** of objects between storage classes.
  - **Transition non-current versions** of objects between storage classes — best for keeping older versions as cheap backups.
  - **Expire current versions** of objects — auto-delete current versions (this only places a delete marker, so the object is not permanently deleted).
  - **Permanently delete non-current versions** of objects.
  - **Delete expired object delete markers and incomplete multipart uploads** — incomplete multipart uploads are parts of a file that were uploaded but never finished; they are useless data, so you can delete them with this checkbox.
- Example rule built in the video: transition non-current versions to **Standard-IA after 30 days** of becoming non-current, keep only the **5 newest non-current versions**, then transition the rest to **Glacier Flexible Retrieval after 90 days**, and permanently delete them after 180 days (the video uses 250 days as a buffer in the console because every storage class has a minimum storage duration — deleting earlier would still charge for the minimum period).
- The console shows a plain-language explanation of the rule: objects become non-current on day 0; on day 30 the 5 newest non-current versions are retained and all others move to Standard-IA; on day 90 the same 5 are retained and the rest move to Glacier Flexible Retrieval; after 250 days the rest are permanently deleted.
- **Important warning:** lifecycle rule days are counted from the object's upload/creation date, not from the day you create the rule. So when you create a rule, some objects may already meet the conditions and could be permanently deleted the same day. Always understand your storage classes and where your current objects should move before creating a rule.
- **MFA Delete practical:** MFA Delete is a legacy feature but still important. It can only be enabled using the AWS CLI, SDK, or S3 REST API — the console shows it as disabled and cannot change it (bucket versioning can be changed in the console, but MFA Delete cannot).
- To enable it, you must log in as the **root user**, because you need the root user's access keys. In IAM → My security credentials, create access keys for the root user, then register them in the AWS CLI using the `aws configure` command (paste the access key and secret access key; region and format can stay default). The video uses AWS CloudShell, the small terminal built into the console, where the AWS CLI is already installed. The instructor notes this is not a best practice in general, but MFA Delete being a legacy feature makes these steps necessary.
- You also need the bucket name, the region (the video uses eu-north-1), and the ARN of your MFA device (copied from Security credentials), plus the current MFA code from your mobile. If the code expires, use the up arrow to call the command again and enter the new code. If no error appears, MFA Delete is enabled — you can confirm it in the bucket's Properties, where MFA Delete now shows as enabled.

**Important things to remember:**
- Manual storage-class change: select the file → Actions → Edit storage class.
- Lifecycle rules are created in Management → Lifecycle configuration.
- Lifecycle days count from the object's creation date, not from the rule creation date — old objects can be deleted immediately when a rule is created.
- Expiring a current version only adds a delete marker; permanently deleting a non-current version removes it for good.
- Minimum storage durations matter: do not set delete days shorter than the storage class's minimum, or add a buffer like the video's 250 days.
- MFA Delete requires the root user, root access keys, the MFA device ARN, and a current MFA code, and it can only be enabled through CLI/SDK/API.

**Example:**
- Rule "Old Objects": non-current versions → Standard-IA after 30 days → Glacier Flexible Retrieval after 90 days → permanently deleted after 250 days, always keeping the 5 newest non-current versions.

---

## 48. S3 Security and Access Control Part I

**Duration:** 00:08:57 | **Video:** https://www.youtube.com/watch?v=c0c7M4-ju7U

**What this video is about:** The two layers of S3 security — identity-based policies (IAM) and resource-based policies (bucket policies) — plus how access is evaluated and why ACLs are now legacy.

**Key Points:**
- S3 security has two different layers:
  - **Identity-based policies (IAM policies):** attached to a principal — a user, group, or role. They answer the question "What can this identity do?" An identity-based policy travels with the identity it is attached to (for example, a policy attached to a group is inherited by the users in that group) and can be applied across different services with Allow or Deny permissions.
  - **Resource-based policies (bucket policies):** attached to a specific bucket. They answer the question "Who can access this resource/bucket?" They Allow or Deny different principals (user, role, or group) access to that specific bucket. They are useful for making a bucket public, giving cross-account access, and adding conditions.
- A bucket policy has almost the same structure as an IAM policy: **Version, Statement, Effect, Principal, Action, Resource, and Condition**.
  - **Principal** is who the statement applies to. `"*"` means everyone; for a specific user you use that IAM user's ARN.
  - **Resource** ARNs have different formats for bucket-level actions (for example, `ListBucket` uses the bucket ARN) and object-level actions (for example, `GetObject` uses the bucket ARN with `/*`).
- Common bucket policy use cases:
  - **Public read for a static website:** a policy that lets everyone download every object in the bucket (`GetObject` on `my-website-bucket/*`). For this you must also uncheck **Block Public Access** on the bucket, either when creating the bucket or afterwards. Only use this kind of policy when you intentionally want to give public access to everyone.
  - **Cross-account access:** a policy that gives a user in another AWS account access to your bucket. Both sides must allow it — the bucket policy allows the other account, but the requester must also have IAM permissions in their own account to perform S3 operations. A good use case is giving a third-party audit team read access to your bucket.
  - **Enforce HTTPS:** a policy can deny HTTP traffic so that only HTTPS traffic is allowed, for example on a public bucket.
- **Policy evaluation order:**
  1. **Explicit Deny** wins over everything — no Allow rule can override it. If Block Public Access is on, public access is denied unless that setting is unchecked.
  2. **Explicit Allow** — access is allowed if an IAM policy or a bucket policy explicitly permits it.
  3. **Implicit Deny (default)** — if no rule mentions the action, access is denied by default.
- **IAM policy vs bucket policy — when to use which:**
  - Use **IAM policies** when you want to give users or groups access to different resources inside your own account — for example, attaching permissions to a group or an IAM role, or for internal access management within AWS only.
  - Use **bucket policies** when you are giving access to another AWS account, when you intentionally want to make a bucket public, or when you want to enforce specific bucket-level rules and audit who accesses the bucket.
  - In easy words: IAM is best for identity permissions; resource-based policies are best for adding guardrails and limits to a specific resource.
- **S3 ACLs (Access Control Lists)** are a legacy feature — since April 2023, AWS treats ACLs as legacy and recommends modern features instead. Bucket policies are much better than ACLs. ACLs become complex over time, and edge cases have to be handled differently. On new buckets, ACLs are already disabled, which is the recommended setting from AWS. If you see ACLs in an old project, either migrate them to bucket policies or leave them as they are. For all new projects, use bucket policies, IAM policies, and IAM roles. Also set bucket ownership to **Bucket Owner Enforced**, so the bucket owner owns every object uploaded to the bucket, no matter who uploads it.

**Important things to remember:**
- Identity-based policy answers "What can this identity do?"; resource-based (bucket) policy answers "Who can access this resource?"
- Evaluation order: Explicit Deny > Explicit Allow > Implicit Deny (default).
- Cross-account access needs permission on BOTH sides: the bucket policy and the requester's IAM policy.
- Public website bucket policy: `s3:GetObject` for Principal `"*"` on `bucket-name/*`, plus Block Public Access must be off.
- ACLs are legacy since April 2023 — use bucket policies and IAM policies for new projects, and set ownership to Bucket Owner Enforced.

---

## 49. S3 Security and Access Control Part II

**Duration:** 00:09:25 | **Video:** https://www.youtube.com/watch?v=6xSlDGw7yVI

**What this video is about:** S3 Access Points, VPC endpoints for private S3 access, Amazon Macie, IAM Access Analyzer, and S3 encryption.

**Key Points:**
- **The problem:** if you have a single bucket (for example, a data lake bucket) and different users or groups access it, a single bucket policy gives different permissions to different users — for example, engineers, analysts, and a reporting service each get different permissions based on their job. Over time that one policy becomes very complex, audits become difficult, there is no clear separation, and someone can end up with more privileges than they should have.
- **S3 Access Points** solve this. An access point is a named endpoint attached to a bucket — think of it as a different door for each user or group. Each access point has its own hostname and its own policy that you configure separately for each requirement. You can also add operational or VPC restrictions to an access point, such as private-only access.
- **VPC endpoints for S3 — private connectivity:** by default, when an EC2 instance downloads data from S3, the traffic leaves your VPC, travels over the public internet to the public S3 endpoint, and comes back to the instance. That means more exposure and possible data transfer costs. With a **VPC endpoint for S3**, traffic stays on a private path inside the AWS network — no public internet exposure. This is the recommended way in production. There are two types:
  - **Gateway endpoint:** works with route tables — you add rules to the route table to send S3 traffic through the endpoint. (Gateway endpoints are the type used for S3.)
  - **Interface endpoint:** used for direct private connections, for example from your on-premises network to AWS, or for a VPC endpoint service.
- **Amazon Macie** finds sensitive data in your buckets. It detects **PII (Personally Identifiable Information)** such as names, emails, phone numbers, IDs, passports, and social security numbers; financial records like credit card numbers and bank account numbers; credentials like API keys, private keys, and passwords; and also health data and custom identifiers you define. Macie is a machine learning service that scans the objects in your S3 buckets and confirms whether sensitive data is present. It also checks public access, encryption status, replication, and bucket-level findings.
- **Who needs Macie:** anyone who must follow compliance rules when handling sensitive data — healthcare, finance, e-commerce, and sometimes government organizations.
- **Macie cost model:** you pay per bucket security check and per GB of data scanned, so you should plan and limit the scope of scanning to keep the cost under control.
- **Macie integration:** findings go into **AWS Security Hub**, and with **EventBridge** you can enable notifications (for example, an alert that sensitive information was found) so you can check and take care of it.
- **IAM Access Analyzer (S3 Access Analyzer):** when you use a bucket in production or a critical environment, you need to analyze who can access it and from where. It is a free policy analysis feature, part of the main IAM Access Analyzer. It inspects your bucket — but unlike Macie, it does **not** inspect your objects. It looks at the bucket policies and access control lists and checks which user or IAM policy can access the bucket. It detects public access (whether it is open to everyone with `"*"` or specific to a principal), external accounts (cross-account access), and policy statements that are harmful to you — for example, it can highlight a new IAM policy that opens your bucket to public access. It is recommended to enable it whenever you use S3 in production or a critical environment.
- **Macie vs Access Analyzer:**
  - **What it analyzes:** Macie analyzes the content *inside* S3 objects; Access Analyzer analyzes bucket policies and access controls.
  - **Question it answers:** Macie answers "Is sensitive data present in the S3 bucket?"; Access Analyzer answers "Who can access the bucket?"
  - **Cost:** Macie is paid (per bucket and per GB scanned); Access Analyzer is free.
  - **Findings:** Macie gives sensitive-data and security findings; Access Analyzer gives access findings.
  - **Integration:** Macie integrates with Security Hub and EventBridge; Access Analyzer is part of the IAM Access Analyzer console.
- **S3 encryption — two types:**
  - **Encryption at rest:** data stored in the bucket is encrypted. Since January 2023, AWS enables **SSE-S3** by default — every object you upload is automatically encrypted at rest with AES-256, at no extra cost, handled automatically in the backend.
  - **Encryption in transit:** data moving between you and S3 is protected — as discussed in the previous lecture, you can deny HTTP traffic so only HTTPS is used.
  - You also have the option of **SSE-KMS**, where you create your own key using AWS KMS (Key Management Service) and use it to encrypt your bucket's objects at rest.

**Important things to remember:**
- One big bucket policy for many different users becomes complex and hard to audit — use S3 Access Points to give each group its own door and policy.
- Default EC2 → S3 traffic goes over the public internet; a VPC endpoint keeps it private inside the AWS network and is the recommended production setup.
- Macie = finds sensitive data *inside* objects (PII, financial data, credentials); paid per bucket and per GB scanned.
- Access Analyzer = finds *who can access* the bucket (public access, cross-account, risky policy statements); free.
- SSE-S3 encryption at rest has been on by default since January 2023, using AES-256, with no extra cost.
- Exam point: Macie answers "is sensitive data there?", Access Analyzer answers "who can get in?"

**Example:**
- A data lake bucket used by engineers, analysts, and a reporting service: instead of one huge bucket policy, create a separate access point for each group, each with its own policy.

---

## 50. S3 Bucket Creation and Configuration

**Duration:** 00:10:08 | **Video:** https://www.youtube.com/watch?v=eXWN7rKWC5c

**What this video is about:** A hands-on practical: creating a bucket, testing versioning, and using bucket policies to make one folder public and another folder private.

**Key Points:**
- To create a bucket, search for S3 in the console and create a new bucket. Give it a name — bucket names must be **globally unique**. If you get an error, change the name slightly and try again.
- Recommended settings for this practical: keep **ACLs disabled**, keep **Block All Public Access enabled** for now, **enable versioning** (since versioning will be tested), and leave the rest of the settings as default.
- **Testing versioning:** create a local file, `demo.txt`, with the content "This is version one" and upload it through the console. Open the file's Versions tab to check its version — it shows as the current version. Then edit the file locally (add new information), upload it again, and open the Versions tab: the first version is now 48 bytes and the new version is 103 bytes. You can see which one is the current version and which is the non-current version, and for each version you can also see its storage class, checksums, and metadata.
- **Public vs private folders:** create two folders in the bucket — one named "public" and one named "private". Upload `demo.txt` into the public folder, and create another file and upload it into the private folder.
- **Testing access:** copy the file's URL, open a private browser window, and try to open it. At first you get **Access Denied**, because Block All Public Access is still on. Go to the Permissions tab → Block Public Access (bucket settings) and uncheck it, then save changes. AWS asks you to confirm because this is a critical choice. After turning it off and refreshing, you still get Access Denied — because no bucket policy has been added yet.
- **Adding a bucket policy:** in the Permissions tab, below Block Public Access, you will find Bucket Policy. Edit it and add a policy with Effect = Allow, Principal = everyone (`"*"`), Action = `s3:GetObject`, and Resource = everything in the bucket (`arn:aws:s3:::bucket-name/*`). Save the changes. Now when you refresh, the file opens — you can see version 1 and version 2 of the file. But the private file also opens, because the policy allowed everything in the bucket.
- **Making only the public folder public:** edit the same bucket policy and add two statements:
  - An **Allow** statement with the ID "Public Read Specific Folder": Effect Allow, Principal everyone, Action `s3:GetObject`, Resource = anything inside the public folder of the bucket.
  - A **Deny** statement: Effect Deny, Principal everyone, Action `s3:GetObject`, Resource = everything inside the private folder.
- After saving, test again: the public file is still accessible, but the private file now gives Access Denied, because the bucket policy denies access to everything in the private folder.
- The lesson: you can change your bucket policies to match your requirements, and you can make your bucket temporarily or permanently public or private as needed.

**Important things to remember:**
- Bucket names must be globally unique across all AWS accounts.
- Turning off Block Public Access alone does NOT make objects public — you also need a bucket policy that allows `s3:GetObject`.
- A policy on `bucket-name/*` makes everything public, including folders you meant to keep private. Use a prefix like `bucket-name/public/*` to limit public access to one folder.
- Remember the evaluation rule: an explicit Deny beats an Allow, so the Deny statement on the private folder wins.
- Each version of a file has its own size, storage class, and metadata — you can see all of this in the Versions tab.

**Example:**
- `demo.txt` version 1 = 48 bytes, version 2 = 103 bytes. After editing the file and re-uploading, version 1 becomes non-current and version 2 becomes current.

---

## 51. S3 Static Website Hosting Part I

**Duration:** 00:04:28 | **Video:** https://www.youtube.com/watch?v=CRicKck-UkE

**What this video is about:** Setting up a static website on S3 with HTML, CSS, and JavaScript files — and why it fails at first with an Access Denied error.

**Key Points:**
- A static website on S3 is built from HTML, CSS, and JavaScript files. The only prerequisites are those files — the instructor already created them, and for this practical you can create them with AI, because the focus is on learning the cloud settings, not on writing the website code.
- **Step 1 — Create a bucket:** go to S3 and create a new bucket with a global name. Because the website must be publicly accessible, **uncheck Block All Public Access** and acknowledge the warning that you know what you are doing. Versioning is not used for this practical, so it stays off.
- **Step 2 — Enable static website hosting:** at the bottom of the bucket's **Properties** tab, find Static website hosting, click Edit, and enable it. Choose the hosting type **"Host a static website"**. Then enter the name of your index document (the main page) and, if you have one, the error document. In this practical the files are `index.html` and `error.html`.
- **Step 3 — Upload the files:** go to the Objects tab, click Upload, and upload all the files — `index.html`, `error.html`, `script.js`, and `style.css`.
- **Step 4 — Test the website:** go back to Properties, where static website hosting now shows a website endpoint link. Click it — and you get an error: **Forbidden / Access Denied**.
- **Why the error happens:** everything was set up — Block Public Access was disabled, static website hosting was enabled, and the files were uploaded — but no bucket policy was added. The bucket was never told which actions it is allowed to do. In Permissions, the bucket policy is empty, so by default the bucket denies all actions from the public. This is the implicit deny rule from the previous lectures: if no explicit Allow is given, access is denied.
- The next lecture shows which policy to attach to the bucket to fix this.

**Important things to remember:**
- Static website hosting is enabled in the bucket's Properties tab, at the bottom.
- You must give an index document (for example, `index.html`) and optionally an error document (for example, `error.html`).
- Unchecking Block Public Access is not enough on its own — without a bucket policy that allows public read, the website gives Access Denied.
- If no policy allows an action, S3 denies it by default (implicit deny).

---

## 52. S3 Static Website Hosting Part II

**Duration:** 00:03:35 | **Video:** https://www.youtube.com/watch?v=cRW_5_O902E

**What this video is about:** Fixing the Access Denied error from Part I by adding a public-read bucket policy, and the limits of S3 static website hosting.

**Key Points:**
- In the previous lecture, the bucket (named "digiskills-site" in the video) was created, Block Public Access was unchecked, static website hosting was enabled, and all the files were uploaded — but opening the website gave an Access Denied error.
- **The fix — add a bucket policy:** go to the **Permissions** tab, open **Bucket Policy**, click Edit, and paste a policy. The policy used here has:
  - ID: "Public Read Object"
  - Effect: Allow (explicit allow)
  - Principal: everyone (`"*"`) — any user, group, or role can access it
  - Action: `s3:GetObject`
  - Resource: the bucket name with `/*`, so the allow applies to every object in the bucket
- After saving the policy and refreshing the page, the website is live. The demo site shows some information about S3 itself, with a little interactivity from JavaScript. All the HTML, CSS, and JavaScript files are properly accessible and running.
- **What you can use it for:** you can host your portfolio on S3, or any simple website — for example, when you are starting freelancing, you can publicly host your CV or resume. Upload the files to S3, disable Block Public Access, enable static website hosting, and add the public-read policy.
- **Limitations:** you cannot host dynamic applications on S3. If your application needs a separate frontend and backend and has to fetch data dynamically, that will not work on S3 static hosting. It is only for static content — HTML, CSS, and JavaScript that runs in the browser.

**Important things to remember:**
- The complete checklist for a live S3 website: create bucket → uncheck Block Public Access → enable static website hosting with index and error documents → upload files → add a public-read bucket policy (`s3:GetObject`, Principal `"*"`, Resource `bucket-name/*`).
- The most common mistake is forgetting the bucket policy — the site will show Access Denied even though everything else is set up.
- S3 static hosting is for static websites only (portfolio, CV, simple site). Dynamic apps with a backend cannot be hosted this way.

---

## 53. Amazon EBS Volume Types Part I

**Duration:** 00:09:01 | **Video:** https://www.youtube.com/watch?v=lKK6blgm1kQ

**What this video is about:** What Amazon EBS is, how it differs from S3, and the SSD-backed EBS volume types: gp2, gp3, io1, and io2.

**Key Points:**
- **What is Amazon EBS?** EBS stands for **Elastic Block Store**. Block storage is like a simple hard disk — the hard drive you attach to your laptop or computer — but in the cloud it is called block storage. You attach it to your EC2 servers, and it is a raw disk that you format with your operating system.
- **Availability Zone specific:** an EBS volume must be in the same Availability Zone as the EC2 instance it is attached to. You cannot attach a volume from one AZ to an instance in another AZ.
- **Lifecycle:** an EBS volume can be deleted together with its EC2 instance, or it can exist independently. By default, the root volume is set to auto-delete when the instance is terminated, but you can disable auto-deletion in the advanced settings.
- **Snapshots:** you can take a backup of an EBS volume, called a **snapshot**. Snapshots are incremental backups of EBS drives. By default, data stored in EBS volumes is encrypted at rest.
- **EBS vs S3:**
  - **S3** is object storage, used for files, documents, images, videos, and any unstructured data. It is accessed over HTTP, and you do not need an EC2 instance to use it.
  - **EBS** is block storage — it works like a hard drive. You need an EC2 server to use it: you mount the volume on the EC2 server and format it with the operating system of your choice.
- **Two categories of EBS volumes**, like real-life storage: **SSD-backed** volumes and **HDD-backed** volumes.
  - **SSD volumes** are optimized for **IOPS** (Input/Output Operations Per Second). Use them when your application does a lot of reads and writes. Main use cases: OS disks, databases, and transactional processing.
  - **HDD volumes** are slower than SSD but are optimized for **sequential** I/O. They are measured by **throughput** (megabytes per second). Best use cases: big data, log storage, and cold archives where you store large volumes of data and read/write operations are less frequent.
- **SSD volume types:**
  - **gp2 (General Purpose SSD, previous generation):** provides about **3 IOPS per GB**. Burst capacity goes up to about 3,000 IOPS. IOPS are tied to volume size — for example, 100 GB gives about 300 IOPS, 500 GB gives about 1,500 IOPS, and 5,000 GB gives about 16,000 IOPS. The bigger the size, the more IOPS you get.
  - **gp3 (General Purpose SSD, current generation):** the successor to gp2 and the **current default EBS volume** when you create an EC2 instance. It provides a baseline of **3,000 IOPS and 125 MB/s throughput**, and can go up to 16,000 IOPS. It is much cheaper than gp2, and it is an elastic volume — you can increase its size without any downtime.
  - **io1 (Provisioned IOPS SSD, previous generation):** gives a very high number of IOPS — up to **64,000 IOPS** and about **1,000 MB/s throughput**. Use it when you have a specific requirement for very high IOPS. It can be attached to more than one EC2 instance (multi-attach).
  - **io2 (Provisioned IOPS SSD, current generation):** the current replacement for io1. It provides an IOPS-to-GB ratio of 500 to 1, offers **99.999% durability** (the transcript audio is unclear on this figure — the correct AWS value is 99.999%), and can go up to 64,000 IOPS and 1,000 MB/s throughput. **io2 Block Express** is a variant with dedicated hardware, sub-millisecond latency, up to **256,000 IOPS** and **4,000 MB/s throughput**, and it also supports multi-attach. These high-end disks are for specific applications that need very high IOPS and throughput, for example SAP, Oracle, SQL Server, and MongoDB clusters.
- The video ends with a comparison table of gp2, gp3, io1, and io2 showing max IOPS, max throughput, IOPS vs size, durability, and whether each is the current generation.

**Important things to remember:**
- EBS = block storage, like a virtual hard disk. It must be in the same Availability Zone as its EC2 instance.
- S3 = object storage, accessed over HTTP, no EC2 needed. EBS = block storage, needs an EC2 instance.
- SSD volumes are measured in IOPS (random read/write); HDD volumes are measured in throughput (sequential read/write).
- gp3 is the current default — 3,000 IOPS and 125 MB/s baseline, cheaper than gp2, and you can scale it without downtime.
- gp2 gives 3 IOPS per GB, so its IOPS grow with size.
- io1/io2 are for very high IOPS (up to 64,000); io2 Block Express goes up to 256,000 IOPS and 4,000 MB/s with sub-millisecond latency.
- io1 and io2 support multi-attach to more than one EC2 instance.

---

## 54. Amazon EBS Volume Types Part II

**Duration:** 00:08:31 | **Video:** https://www.youtube.com/watch?v=4tL7Dxx6CNk

**What this video is about:** The HDD-backed EBS volume types (st1 and sc1), how to choose the right volume, EBS snapshots, the Recycle Bin, and EBS encryption.

**Key Points:**
- **Why use HDD volumes?** When your requirement is sequential I/O, or you have a data stream that reads data in order, HDD volumes are the right choice. They are also lower cost than SSD volumes.
- **st1 (Throughput Optimized HDD):** provides about **500 MB/s throughput** with a maximum of **500 IOPS**. You can create volumes from **125 GB to 16 TB**. It cannot be used as a boot drive — the OS boot drive is usually a gp3 volume; you cannot use an HDD volume for the operating system boot disk.
- **sc1 (Cold HDD):** the lowest-cost EBS volume from AWS. It provides about **250 MB/s throughput** and **250 IOPS**, and can be provisioned from **125 GB to 16 TB**. (The transcript audio says "15 GB" here, but the correct minimum size for sc1 is 125 GB, same as st1.) It is the lowest per-GB EBS volume AWS offers.
- **When to use HDD volumes:** for cold data archives where you store data you do not access very often, for rarely-read documents, and for big data workloads — for example, Hadoop or Spark-based applications.
- **How to choose a volume:** the video shows a full comparison table of all six types (gp2, gp3, io1, io2, st1, sc1) with category, maximum IOPS, maximum throughput, and best use case. First understand your application's requirements — how frequently it accesses data — and then choose the drive. By default, start with **gp3** for most workloads; if you run into IOPS problems, move to a provisioned IOPS SSD like io1 or io2; if you need fewer IOPS or your data is not accessed frequently, go to a cheaper HDD volume.
- **EBS Snapshots:** a snapshot is simply a backup of an EBS volume — a backup of your hard disk. AWS creates an image of the volume, copies all its data into a file, and stores that snapshot in an S3 bucket you provide as the destination. Later, you can create a new EBS volume from that snapshot and all the backed-up data is restored easily.
- **Snapshots are point-in-time:** for example, if you have a 100 GB volume with about 50 GB of storage used, the snapshot copies only the data that exists at the moment you take it. Any data you add afterwards is not in that backup — for that you need another snapshot, or an automated backup.
- **Snapshots are incremental:** the first snapshot of a 100 GB volume with 50 GB used is 50 GB, not 100 GB. If you take another snapshot a month later and you have added 10 GB (now 60 GB used), only the new 10 GB is added to the previous snapshot. So you do not pay S3 storage costs for unused space — you only pay for the data you actually use. When you restore, the full 100 GB volume is restored with all 50 or 60 GB of data.
- **Snapshots are portable:** because the snapshot is stored in S3, which is a regional resource, you can restore it into a different Availability Zone. If your volume was in AZ A, you are not forced to restore the snapshot in AZ A — you can restore it in AZ B or C as well.
- **Best practice for snapshots:** it is best to stop your instance before taking a snapshot, because a running instance can sometimes cause issues. Snapshots are especially useful when you are running a database on your virtual machine (EC2 server).
- **Recycle Bin:** a protection feature against accidental deletes. If you delete a snapshot accidentally, you can recover it from the Recycle Bin. This is useful in production, where someone might delete a snapshot by mistake and you can easily get it back.
- **EBS encryption:** when you take a snapshot, AWS enables encryption at rest by default. Encryption in transit depends on your instance and volume, but it is also encrypted by default. For keys, you can use **AWS managed keys**, which AWS creates itself in the backend and uses to encrypt things for you, or you can use **KMS** to create your own keys and use them to encrypt your EBS snapshots. EBS encryption is enabled by default and AWS takes care of it in the backend.

**Important things to remember:**
- st1 = Throughput Optimized HDD: ~500 MB/s, max 500 IOPS, 125 GB–16 TB, cannot be a boot volume.
- sc1 = Cold HDD: ~250 MB/s, 250 IOPS, 125 GB–16 TB, lowest-cost EBS volume.
- HDD volumes are for sequential I/O, big data (Hadoop/Spark), and cold archives — not for boot drives or heavy random read/write.
- Default choice for most workloads: start with gp3; go to io1/io2 if you need more IOPS; go to HDD if you need low cost and infrequent access.
- Snapshots are point-in-time and incremental — you pay only for the data actually used, and a later snapshot stores only the changed blocks.
- Snapshots are stored in S3 and can be restored into a different Availability Zone.
- Stop the instance before taking a snapshot when possible, especially for databases.
- Deleted snapshots can be recovered from the Recycle Bin.
- EBS encryption is on by default; you can use AWS managed keys or your own KMS keys.

---
---

## A note on the transcripts

These notes were written from the YouTube transcripts of each video. The transcripts are auto-generated and auto-dubbed, so a few small errors were fixed using standard AWS knowledge:

- Video 31: the transcript's final lines are cut off mid-sentence, and the policy version is 2012-10-17.
- Video 33: "IDE of an STS" in the transcript is AWS STS (Security Token Service).
- Video 35: the test file is `index.txt` (transcript says "index.xt").
- Video 39: the transcript cuts off mid-sentence at the end, so the last use case is incomplete.
- Video 41: the transcript cuts off near the end, so the third use case of object tags is not covered.
- Video 42: the transcript cuts off mid-sentence at the very end, but the demo's outcome is clear.
- Video 44: the S3 Glacier Deep Archive minimum storage duration is 180 days.
- Video 46: the feature is S3 Object Lock (WORM protection), not "Object Log".
- Video 53: io2 durability is 99.999%.
- Video 54: the sc1 minimum volume size is 125 GB.
