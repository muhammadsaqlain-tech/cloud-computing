# Week 1 — Introduction to Cloud Computing

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 03:58:38 | **Videos:** 27

This file covers the first week of the course: what cloud computing is, the AWS platform, service and deployment models, the free tier and account setup, EC2, Linux basics, and Amazon Machine Images. Each video has its own section with the video link, the key points, the important things to remember, and an example where the video gives one.

## Table of Contents

1. [Introduction to Course and Instructor](https://www.youtube.com/watch?v=LhSVlwtf5c0) — 00:03:10
2. [Introduction to Cloud Computing Part I](https://www.youtube.com/watch?v=J_zCzPG8bU4) — 00:17:02
3. [Introduction to Cloud Computing Part II](https://www.youtube.com/watch?v=LRGFTaIXf_8) — 00:09:29
4. [AWS Overview and Market Position](https://www.youtube.com/watch?v=3WSs-6eaQIA) — 00:05:37
5. [Cloud Service Models Part I](https://www.youtube.com/watch?v=V9m4_xkAfM0) — 00:07:02
6. [Cloud Service Models Part II](https://www.youtube.com/watch?v=ZtgXGbt2Vhg) — 00:06:01
7. [Cloud Deployment Models](https://www.youtube.com/watch?v=iKIOWZ0qXek) — 00:13:19
8. [AWS Global Infrastructure Part I](https://www.youtube.com/watch?v=3JIwK4N0V8c) — 00:09:28
9. [AWS Global Infrastructure Part II](https://www.youtube.com/watch?v=okkd_JNN500) — 00:07:54
10. [AWS Free Tier and Account Setup](https://www.youtube.com/watch?v=PYYbgvbQYXc) — 00:09:05
11. [AWS Shared Responsibility Model](https://www.youtube.com/watch?v=QScpEZTdjq4) — 00:08:04
12. [AWS Management Console Navigation](https://www.youtube.com/watch?v=fPACM6TVXEA) — 00:09:12
13. [Building a Career in Cloud Computing - Part I](https://www.youtube.com/watch?v=GhzpsA7u-RI) — 00:07:21
14. [Introduction to EC2](https://www.youtube.com/watch?v=7ig2QnXyPos) — 00:07:18
15. [EC2 Instance Types and Selection Part I](https://www.youtube.com/watch?v=wAQ4FtwgbAA) — 00:05:23
16. [EC2 Instance Types and Selection Part II](https://www.youtube.com/watch?v=vPvNZ37IKyw) — 00:07:00
17. [EC2 Pricing Models Part I](https://www.youtube.com/watch?v=zK0bWpuD33I) — 00:05:48
18. [EC2 Pricing Models Part II](https://www.youtube.com/watch?v=wWN3BzZwRjs) — 00:07:34
19. [Security Groups and Network Access Part I](https://www.youtube.com/watch?v=cRndOfIEkh0) — 00:07:54
20. [Security Groups and Network Access Part II](https://www.youtube.com/watch?v=xLdiF7DwzF0) — 00:07:38
21. [Key Pairs and Instance Access](https://www.youtube.com/watch?v=IuK8wF7yK8w) — 00:16:15
22. [EC2 Instance Lifecycle](https://www.youtube.com/watch?v=MbHfy2cbl2M) — 00:08:24
23. [Launching Linux EC2 Instance](https://www.youtube.com/watch?v=YeRWeN9SeSI) — 00:09:40
24. [Introduction to Linux Operating System Part I](https://www.youtube.com/watch?v=m0oxSn0TpCg) — 00:07:40
25. [Introduction to Linux Operating System Part II](https://www.youtube.com/watch?v=2jIKjBQyy9U) — 00:17:24
26. [Connecting and Configuring EC2](https://www.youtube.com/watch?v=RvfzIs8IXu4) — 00:08:37
27. [Amazon Machine Images](https://www.youtube.com/watch?v=2N2C2D9a_PA) — 00:09:19

---

## 1. Introduction to Course and Instructor
**Duration:** 00:03:10 | **Video:** https://www.youtube.com/watch?v=LhSVlwtf5c0

**What this video is about:** A welcome to the course, explaining why cloud computing matters today and introducing the instructor, Abdul Hadi.

**Key Points:**
- In the past, a company that wanted to run a website, store data, or use an application had to buy big, expensive servers and hire employees just to maintain them.
- Buying a server means a huge upfront cost, plus the cost of staff to keep it running and guarantee its uptime.
- In the cloud computing era, you do not need to buy heavy servers yourself. You can rent a CPU or a server easily, at any time, and you pay only for what you use.
- There is no need to buy a server for lakhs of rupees and then stop using it after one or two months — the cloud removes that waste.
- In this course you will learn how to create servers, how to use different types of storage for your data, and all the important cloud computing skills, with practical examples for each one.
- The instructor is Abdul Hadi, with almost 4 years of experience in the cloud industry, working with different companies in different industries.
- His certifications include Certified Kubernetes Administrator, AWS Solutions Architect Associate, Google Cloud Professional Cloud Architect, and 2–3 Oracle Cloud Infrastructure certifications.
- Apart from the cloud industry, he is the founding Chief Technology Officer (CTO) of a US-based company, The Freelance PM Club.
- He is also an AWS Community Builder — an international AWS program that invites builders and community members from around the world. As a Community Builder he gets the chance to speak at different places and talk with students about their problems and how to solve them.

**Important things to remember:**
- Cloud = rent computing power instead of buying servers; pay only for what you use.
- This course focuses on AWS and covers servers, storage, and all core cloud skills with practical examples.
- The instructor's background: 4 years in cloud, AWS Solutions Architect Associate, Google Cloud Professional Cloud Architect, Certified Kubernetes Administrator, and Oracle Cloud certifications.

---

## 2. Introduction to Cloud Computing Part I
**Duration:** 00:17:02 | **Video:** https://www.youtube.com/watch?v=J_zCzPG8bU4

**What this video is about:** What a server is, why buying your own servers causes problems, and what cloud computing is — including its definition, history, and the five NIST characteristics.

**Key Points:**
- **What is a server?** A powerful computer designed to provide services, data, or resources to other computers over a network. You host a website on it, or a company uses it to serve its users.
- A server has four main characteristics:
  - **Always on:** It runs 24 hours a day, 7 days a week, 365 days a year. A computer that is not running 24x7 is not really a server.
  - **Multi-user:** Many users can connect to one server at the same time. For example, you, your friends, and your family can all use daraz.pk at once because a server is running behind it.
  - **Reliable:** A server must not shut down or break. If the server running Daraz.pk goes down, the business loses money and customers cannot buy anything.
  - **Networked:** A server is connected to other servers, through an internal or an external network.
- **Restaurant example:** A server works like a waiter in a restaurant. The waiter shows you the menu, you order, and the food comes to you. In the same way, you open a website, click on a product, add it to the cart, and the server sends you the next page. One server serves many people at the same time.
- **Problems before cloud computing:** To host a website you had to buy a server, which costs around 2 to 5 lakh rupees. Then you had to hire someone who knew how to run it, find a room to keep it in, and arrange electricity and internet for it. All of this together — room, servers, staff, electricity, internet, cooling — is a data center.
- **Scaling problem:** Scaling means increasing or decreasing resources. During a Ramadan or Eid sale on Daraz, traffic jumps suddenly and one server cannot handle so many users — it slows down or crashes. You must buy another server, with more electricity, internet, and cooling costs. After the sale, traffic drops and you no longer need two servers, but you are still paying for both. So manual scaling is slow, expensive, and hard.
- **Cloud computing definition:** The on-demand delivery of computing services over the internet with pay-as-you-go pricing. Three key ideas in this definition:
  - **On-demand:** You get a server when you need it — just go to a website, pick the server you want, and add it. No shopping for hardware.
  - **Internet access:** You can access cloud services from anywhere in the world, from a mobile, laptop, or PC — you only need internet access.
  - **Pay-as-you-go:** You pay only for what you use.
- **Electricity example for pay-as-you-go:** You do not build your own power plant at home. You take electricity from LESCO or WAPDA, use what you need, and get a bill at the end of the month for the units you used. Cloud works the same way. If one hour of a server costs 1,000 PKR and you use it for 6 hours, you pay only 6,000 PKR — instead of buying the whole server for 2 or 3 lakh rupees and selling it later.
- **History of cloud computing:** In the 1960s, computer scientists already thought that instead of every person buying a computer, there should be a place with many servers that could be rented out. But computers were not easily available then. In 2006, Amazon — an e-commerce store — had built a huge data center for its own needs and started renting out parts of it. That became Amazon Web Services (AWS). Later Google launched App Engine and Microsoft launched Azure.
- **NIST definition:** Cloud computing is a model for enabling convenient, on-demand network access to a shared pool of configurable computing resources that can be rapidly provisioned and released with minimal management effort.
- **The five NIST characteristics:**
  1. **On-demand self-service:** If you need two servers, you can get two immediately from a website — no need to visit a shop or a person.
  2. **Broad network access:** You can access and manage your servers from anywhere, over the internet.
  3. **Resource pooling:** The provider takes a big server and divides it into smaller parts for many users. For example, a server with 100 GB RAM can be split so one person gets 5 GB, another 10 GB, and another 50 GB. This is done through software (virtualization).
  4. **Multi-tenancy:** Many customers share the same physical infrastructure but stay logically separate. On GitHub, you and your friend both have accounts and upload your own code, but neither of you can see the other's private repositories without permission. Gmail works the same way — everyone has their own inbox, and nobody can read anyone else's emails.
  5. **Rapid elasticity:** You can quickly add servers when demand rises (like a Ramadan sale) and remove them when demand falls.
  6. **Measured service:** You pay according to what you used — a server used for 6 hours is billed for 6 hours; a server used 24x7 for a month is billed for 30 days. (The video says "five" characteristics but lists these six points — on-demand self-service, broad network access, resource pooling, multi-tenancy, rapid elasticity, and measured service. In the standard NIST list, multi-tenancy is part of resource pooling, which makes five.)

**Important things to remember:**
- Server = powerful computer that provides services/data to other computers; always on (24x7x365), multi-user, reliable, networked.
- Old way: buy a server for 2–5 lakh rupees + hire staff + room + electricity + internet + cooling = a data center.
- Cloud computing = on-demand delivery of computing services over the internet with pay-as-you-go pricing.
- The three key ideas: on-demand, internet access, pay-as-you-go.
- Cloud history: idea in the 1960s, AWS launched in 2006, then Google App Engine and Microsoft Azure.
- The NIST characteristics: on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service — plus multi-tenancy (many customers sharing one physical system, logically isolated).

**Example:** Daraz.pk during a Ramadan sale — traffic spikes, one own server crashes, but on the cloud you add servers in minutes and remove them after the sale, paying only for the hours used.

---

## 3. Introduction to Cloud Computing Part II
**Duration:** 00:09:29 | **Video:** https://www.youtube.com/watch?v=LRGFTaIXf_8

**What this video is about:** The six benefits of cloud computing, a comparison of on-premises vs cloud, when cloud is NOT the right choice, and an introduction to the "Big Three" cloud providers.

**Key Points:**
- There are six benefits of cloud computing:
  1. **Cost efficiency:** With your own server, you pay a large amount in advance (2, 3, or 4 lakh rupees). On the cloud, you pay only for what you used — 6 hours, 10 hours, or 30 days, whatever it is.
  2. **Scalability:** You can create 3–4 servers in minutes when you need them (for example, during a sale) and delete them in minutes when you do not need them.
  3. **Reliability:** Cloud gives you infrastructure that is always available. Your server is highly available across 3–4 locations, so if it goes down in one location, the same server can easily run in another location.
  4. **Agility:** Cloud has many services beyond just storage and servers. A web application developer does not need to install packages again and again — AWS has services that let you publish your project quickly.
  5. **Global reach:** AWS itself is in almost 33 regions, including the US, Europe, Asia, and Australia. You can choose any region according to your need — if your customer is in the US, deploy in the US; if in Asia, deploy in Asia.
  6. **Security:** With your own server you need one person to manage it and sometimes a separate person for its security. On the cloud, the hardware security and much of the software security are managed by the cloud provider — cloud providers invest very heavily in security. (Some security is still your own responsibility — this is covered in detail later in the course.)
- **On-premises vs cloud comparison:**
  - **Upfront cost:** On-premises, you pay the full cost from your own pocket in advance. On the cloud, this cost is minimal — at the end of each month you pay only for what you used that month.
  - **Scale time:** With your own server, buying another server, bringing it in, and maintaining it is a big headache. On the cloud, you create or delete 3–4 servers with a few clicks.
  - **Maintenance:** With your own server you may need to hire a professional to maintain it. On the cloud, you do not maintain any hardware — you do not even know where your hardware is hosted.
  - **Global deploy:** If your customer is in the US and you are freelancing from Pakistan, you cannot easily buy and host a server for them in the US. Cloud lets you provision a server in any of its regions.
  - **Security:** With your own server you must manage all security best practices yourself. On the cloud, the provider manages all hardware-related security.
  - **Experimentation speed:** Developers and DevOps engineers often want to test things. Instead of buying a server to test a product, you provision one on the cloud with a few clicks, test it, and delete it when done.
- **Cloud is not always the best choice.** Sometimes buying and managing your own server (on-premises) is easier:
  - **Data and laws:** Many companies like banks and healthcare departments prefer to manage their own data and servers themselves. In the European Union, some laws force companies to manage their own servers.
  - **Workloads that run better on-premises:** Some companies have products that run more easily on their own servers than on the cloud.
  - **Hybrid cloud:** A mix — for example, out of 10 servers, 5 are on the cloud and 5 are on-premises (on servers you bought yourself). Many companies prefer to keep some servers on the cloud and some on-premises.
- **Choosing cloud is a big decision.** Before recommending cloud to a customer or client, first listen to their requirements: do they have security or legal issues, are there country or state laws forcing them to manage their own data or servers, or do they have products that run better on their own servers? If so, do not recommend cloud — run their services on-premises. Cloud is not a 100% universal solution; it all depends on the requirements.
- **Cloud providers:** There are many cloud providers, but this course covers one in detail. The "Big Three" are:
  - **Amazon** (the e-commerce store) created **AWS — Amazon Web Services**.
  - **Microsoft** (the company behind Windows) created **Microsoft Azure**.
  - **Google** (the search engine company) created **GCP — Google Cloud Platform**.
- **Market share (as given in the video):** AWS 31–32%, Azure 23%, GCP 11%, and other clouds 34%. (The numbers add up to about 100%.)
- **AWS details:** Launched in 2006, 31–32% market share, more than 200 services. Some customers are Netflix, Airbnb, NASA, Samsung, and the US Department of Defense (DoD). There are millions of other customers too.
- **Azure** integrates well with the Microsoft ecosystem — Microsoft Word, PowerPoint, and other Microsoft products.
- **GCP** is stronger for data analytics and AI/ML (artificial intelligence and machine learning) workloads.
- **Why learn AWS?** AWS is the best place to start in cloud computing. There are many job opportunities, many certifications you can apply for after this course, and many different skills to learn.

**Important things to remember:**
- Six benefits: cost efficiency, scalability, reliability, agility, global reach, security.
- On-premises = high upfront cost, slow scaling, you maintain the hardware, you manage all security. Cloud = minimal upfront cost, fast scaling, no hardware maintenance, provider manages hardware security.
- Cloud is NOT always right: banks, healthcare, and government often stay on-premises because of data laws (for example, EU laws) or because their workloads run better on their own servers.
- Hybrid cloud = some servers on the cloud, some on-premises.
- Big Three: AWS (Amazon), Azure (Microsoft), GCP (Google). Market share: AWS ~32%, Azure ~23%, GCP ~11%, others ~34%.
- AWS launched in 2006, 200+ services, customers include Netflix, Airbnb, NASA, Samsung, US DoD.

---

## 4. AWS Overview and Market Position
**Duration:** 00:05:37 | **Video:** https://www.youtube.com/watch?v=3WSs-6eaQIA

**What this video is about:** An overview of AWS — how it started, its size today, its main service categories, its market position, the AWS console, and the AWS certification path.

**Key Points:**
- AWS (Amazon Web Services) launched in 2006. In that year it launched two major services: **Amazon S3** and **AWS EC2**.
  - **EC2 (Elastic Compute Cloud)** is a server you rent from AWS.
  - **Amazon S3 (Simple Storage Service)** is a place to store files.
- For the first time in 2006, developers could launch a server with just a credit card or a debit card.
- **AWS by the numbers (at the time of recording):** about $90 billion in revenue, 31–32% global market share, more than 200 services, 39 regions, 105 Availability Zones, and millions of customers including Netflix, Airbnb, NSA, Samsung, and the US Department of Defense. These statistics change over time — the instructor suggests Googling the current revenue numbers whenever you watch the video.
- **Main AWS service categories:** Compute, Storage, Database, Networking, and Security and Monitoring. Each category will be discussed in detail in the upcoming sections, including how to use each service.
  - **Compute:** EC2 (used as a server) and Lambda (a serverless function).
  - **Storage:** S3 (Simple Storage Service) for storing files and videos, and EBS (Elastic Block Store), which you attach to a server like a hard drive.
  - **Database:** RDS (Relational Database Service), which includes MySQL, PostgreSQL, and SQL Server; and DynamoDB, a NoSQL database (similar in style to MongoDB).
  - **Networking:** VPC (Virtual Private Cloud), Route 53 (a DNS service), and CloudFront (a CDN — Content Delivery Network — that delivers your content fast to users everywhere).
- **Market position:** AWS ~32%, Azure ~23%, Google Cloud ~11%, and other clouds ~34% (including IBM Cloud, Heroku, and DigitalOcean). These numbers change over time.
- **Why AWS is strong:** It is the pioneer of cloud computing, so it has the best ecosystem and the biggest community. There are many AWS communities in Pakistan too, locally, which you can join. AWS also has very good certifications, from Foundational to Associate to Professional and Specialty levels.
- **The AWS console:** At the top there is a search bar where you can search for services. On the right side there is a Region selector (highlighted with a green box in the video), which also shows service catalogs. In the top-right corner is the Account and Billing section, where your account ID, billing, and account information are shown.
- **AWS certification path:** After this course you can apply for a Foundational certification — these are preferred for beginners. Check your knowledge first; free practice tests are available for every certification. After the Associate level, which is for people with 2–3 years of cloud computing experience, come the Professional and Specialty certifications, which are the toughest.

**Important things to remember:**
- AWS launched in 2006 with S3 (storage) and EC2 (server).
- AWS numbers at recording time: ~$90B revenue, 31–32% market share, 200+ services, 39 regions, 105 Availability Zones.
- Main categories: Compute (EC2, Lambda), Storage (S3, EBS), Database (RDS, DynamoDB), Networking (VPC, Route 53, CloudFront), Security and Monitoring.
- Market share: AWS ~32%, Azure ~23%, GCP ~11%, others ~34%.
- Certification path: Foundational (beginners) → Associate (2–3 years experience) → Professional and Specialty (hardest). Free practice tests exist for every certification.
- The AWS console has a search bar on top, a Region selector on the right, and Account and Billing in the top-right corner.

---

## 5. Cloud Service Models Part I
**Duration:** 00:07:02 | **Video:** https://www.youtube.com/watch?v=V9m4_xkAfM0

**What this video is about:** The cloud service models IaaS and PaaS — what each one is, who manages what, and how they compare.

**Key Points:**
- This lecture covers the three major service models: **IaaS, PaaS, and SaaS**. This part covers the first two; SaaS is covered in Part II.
- **The technology stack:** Before understanding the models, you need to understand the layers of a technology stack. At the bottom are physical hardware and virtualization, which the cloud provider always gives you. In the middle are the OS (operating system), runtime, and middleware — who manages these depends on whether you use IaaS or PaaS. At the top are the application and data, which are always the customer's responsibility.
- **Virtualization:** In simple words, dividing one big server into smaller servers. The provider does this for you.
- **IaaS — Infrastructure as a Service:**
  - The provider manages the physical infrastructure and virtualization. The customer manages everything above that: OS, runtime, middleware, data, and application.
  - Main reason to use IaaS: **maximum control**.
  - AWS example: **EC2 instance (Elastic Compute Cloud)**. The provider gives you the instance through physical hardware, virtualization, and networking. When you create an EC2 instance, its security configuration, backups, OS, runtime, applications, and data are your responsibility. Keeping it secure and highly available is your (or your client's) job.
- **PaaS — Platform as a Service:**
  - The provider manages the infrastructure **and** the platform layer. The customer manages only the application and data.
  - The platform layer includes the OS, runtime, and middleware — in IaaS these were the customer's responsibility, but in PaaS they become the provider's responsibility (AWS, Azure, or GCP).
  - Main focus: **developer focus**. If you are a developer with no infrastructure engineer and not much infrastructure knowledge, PaaS is for you.
  - AWS example: **AWS Elastic Beanstalk**. You manage only the application and data; the provider manages middleware, runtime, OS, and infrastructure. You deploy your code — a website or backend code in Python, JavaScript, Java, or any supported language — and within a few seconds your application is live. You do not worry about which infrastructure or server to use or how to do the networking; AWS manages all of that.
  - PaaS is mainly used by developers and startups, and it gives you **faster time to market** — your product reaches users sooner.
- **IaaS vs PaaS comparison:**
  - **Control:** IaaS gives the highest control. If you need something PaaS cannot provide — for example, a library that is not supported — you use IaaS (EC2). PaaS gives medium control: sometimes you have the supported languages you need, sometimes you do not.
  - **OS:** In IaaS you manage the OS yourself. In PaaS you do not need to.
  - **Applications:** In both IaaS and PaaS, the customer manages the applications.
  - **Speed to deploy:** IaaS deployment is a bit difficult and slow if you do not know infrastructure well. In PaaS, the infrastructure and networking are already provided and assembled, so deployment is much faster.
  - **Expertise:** IaaS needs a lot of skills — networking, Linux, Windows, and other high-level knowledge. PaaS does not need these skills for deployment; you only need to know how to write and deploy your code.

**Important things to remember:**
- Three service models: IaaS (Infrastructure as a Service), PaaS (Platform as a Service), SaaS (Software as a Service).
- Stack layers (bottom to top): physical hardware, virtualization, OS, runtime, middleware, application, data. Provider always manages hardware and virtualization; application and data are always the customer's.
- IaaS: provider manages hardware + virtualization; customer manages OS, runtime, middleware, app, data. Example: EC2. Main benefit: maximum control.
- PaaS: provider manages hardware, virtualization, OS, runtime, middleware; customer manages only app and data. Example: Elastic Beanstalk. Main benefit: developer focus and fast deployment.
- Virtualization = dividing one big physical server into smaller servers.

**Example:** A developer writes a website in Python and deploys it on Elastic Beanstalk — AWS handles the server, OS, and networking, and the app is live within seconds.

---

## 6. Cloud Service Models Part II
**Duration:** 00:06:01 | **Video:** https://www.youtube.com/watch?v=ZtgXGbt2Vhg

**What this video is about:** SaaS (Software as a Service), the control-vs-convenience spectrum across all three service models, how to choose between them, and AWS examples of each model.

**Key Points:**
- **SaaS — Software as a Service:** In this model, the provider manages the service for you, manages the application layer for you, and deploys the software for you. The customer only manages their own data and personalizes the software's settings. Nothing else is the customer's responsibility.
- **How SaaS is different:** You do not need to install the service, you do not need to deploy or manage the application, and you do not need any infrastructure knowledge. It is what you use when you need **maximum convenience**.
- **SaaS examples:** Gmail, Salesforce, Microsoft Office 365 (now a web app), Dropbox, and Zoom. If you have used any of these, you have already been using SaaS.
- **Who uses SaaS?** Almost everyone — single users, small to medium businesses, and sometimes large enterprises too (for example, Microsoft Office 365).
- **SaaS advantages:** No infrastructure responsibility at all. You just create an account, log in, and use the software in whatever way suits you.
- **SaaS trade-off:** There is almost no customization of the application itself. You cannot change the application's code. At most, you can change some settings — for example, some settings in Gmail.
- **SaaS in the table:** The provider manages everything; the customer manages only user settings and data input. The customer has the **least control** and the **highest convenience**. You do not need much technical expertise — you only need to know how to use the product.
- **The convenience vs control spectrum:** As you move from IaaS to PaaS to SaaS, control decreases and convenience increases.
  - If you want maximum control and maximum responsibility, use IaaS.
  - If you want a balance — you manage your code and the provider manages your infrastructure — use PaaS.
  - If you want only convenience and do not want to manage anything — you just want to use a product or an app like Gmail — use SaaS.
- **How to choose (the decision diagram):** If a freelance client or a boss in a company asks you how to choose between the three models, ask a series of questions:
  - How much technical expertise do you have? If the team has strong technical expertise and wants full control and customization over their infrastructure, use IaaS.
  - If the client or company has only developers and wants to focus only on development, with no infrastructure skills or knowledge, PaaS is the best option for them.
  - If they just want to use an email service or any ready-made product — they do not want to build it or host it — SaaS is the best option.
- **Practical rule:** If you develop a website and you need customizations on the server, use IaaS. If it is a basic web app, you can use PaaS. If a web app like the one you need already exists and you can just use it, use that SaaS product.
- **AWS examples of the three models:**
  - **IaaS:** EC2, EBS, VPC.
  - **PaaS:** Elastic Beanstalk and Lambda.
  - **SaaS:** Amazon QuickSight and Amazon Connect.
  - AWS provides all three models, and there are many other services that fit into these three models too.
- **Summary in one word each:** IaaS is when you need the **most control**, PaaS is when you need **deployment speed**, and SaaS is when you need **simplicity and convenience**.

**Important things to remember:**
- SaaS: provider manages everything; customer manages only data and settings. Examples: Gmail, Salesforce, Office 365, Dropbox, Zoom.
- Control decreases and convenience increases as you move IaaS → PaaS → SaaS.
- One-word summary: IaaS = most control, PaaS = deployment speed, SaaS = simplicity/convenience.
- AWS examples: IaaS — EC2, EBS, VPC; PaaS — Elastic Beanstalk, Lambda; SaaS — QuickSight, Amazon Connect.
- Choosing rule: strong technical skills + full control needed → IaaS; only developers, no infrastructure skills → PaaS; just want to use a ready product → SaaS.

---

## 7. Cloud Deployment Models
**Duration:** 00:13:19 | **Video:** https://www.youtube.com/watch?v=iKIOWZ0qXek

**What this video is about:** The five cloud deployment models — public, private, hybrid, multi-cloud, and community — how they differ, their benefits and limits, and how to choose between them.

**Key Points:**
- The main question in this lecture: **is the infrastructure shared with others, or do you own it by yourself?**
- There are five deployment models: public cloud, private cloud, hybrid cloud, multi-cloud, and community cloud.
- **Public cloud:** The infrastructure is owned by the provider (AWS, Azure, GCP) and shared by different organizations, accessed over the internet. The same physical hardware is shared by many different users.
  - **Main benefit: cost sharing.** Buying your own server is very costly, but if you share a resource, you share its cost too.
  - **Elasticity:** You can easily create and destroy resources as needed.
  - **Best for:** Startups with a good product idea that want to deploy quickly; modern applications like Gmail, Salesforce, and Dropbox, which are all hosted on some public cloud; and enterprise workloads with variable traffic, like an Eid or Ramadan sale where users are sometimes many and sometimes few.
  - **Main limitation:** The infrastructure you use is physically shared with others. Some countries, states, or regions have data sovereignty laws you must follow — sometimes the law says you cannot share a server with someone else, or your data must stay (reside) in your own country or region. Because of this, some companies like banks, healthcare organizations, and governments prefer not to go to the public cloud.
- **Private cloud:** You buy all the servers and networking yourself, hire a workforce to maintain them, and build a small data center.
  - **Benefits:** You have full control over all your servers; the hardware is physically in your preferred location; and it follows your compliance requirements.
  - **Trade-offs:** You spend a large amount of capital (upfront money) to buy servers, maintenance, switches, and networks. Scaling is difficult — when you sometimes have more customers and sometimes fewer, scaling a physical server is hard. And there is operational complexity — you must hire a workforce to maintain those servers and switches.
- **Hybrid cloud:** Public cloud + private cloud, connected so that data and applications can move between them.
  - **How are they connected?** Two major options: a **VPN** (your traffic goes encrypted over the internet) or a **dedicated connection** (you connect the public cloud to your private cloud directly through a physical line). Which one you choose depends on your requirements. Some laws or compliance rules require a VPN; others require a separate dedicated connection so your data does not travel over the internet at all.
  - **Example:** A bank keeps its sensitive financial data in a private cloud on physical hardware that is not shared with anyone. Less sensitive applications, like marketing or HR department apps, are hosted on the public cloud because they are easy to host there.
- **Multi-cloud:** Using more than one cloud provider — for example, AWS together with Azure, or Azure with GCP, or GCP with AWS.
  - **Why do organizations do it? Vendor lock-in.** If you depend on one vendor for a specific service, or their regions go down temporarily, you are stuck. So organizations host part of their data on one cloud provider and part on another.
  - **Best-of-breed:** Sometimes AWS has very good compute services, but Azure has very good integration with Office products like Microsoft Word and Excel. So you use Azure for those integrations and AWS for your compute.
  - **Redundancy:** Spreading across providers also gives you a backup if one provider fails.
  - **Difficulties:** You need professionals who know AWS **and** professionals who know Azure — finding that combined skill set is quite difficult. Management and security also get harder, because you must manage and secure each cloud provider separately.
- **Community cloud:** Shared infrastructure for a specific industry or a group with common requirements.
  - **Example:** Government institutions. Government data is highly sensitive and must be protected as much as possible. So providers like AWS and Azure build separate regions only for government institutions, so that compute and resources are provided only to government institutions. That specific region or data center cannot be sold to anyone else. This is also called a **government cloud**.
  - **Cost** is shared, like in a public cloud. **Control** is moderate, because organizations must follow the specific laws of that industry or group.
  - **Best for:** Governments, healthcare, and financial institutions.
- **Comparison table (from the video):**
  - **Public:** Providers are AWS, Azure, GCP; anyone can access it; cost is lowest (pay-as-you-go); control is low; best for startups, modern apps, and variable workloads.
  - **Private:** A single organization buys its own dedicated servers and uses them itself; cost is higher, but control is very high; helps follow compliance and laws.
  - **Hybrid:** Combination of public and private cloud; balanced control (full access to your private cloud, limited control over the public cloud); used by enterprises and financial institutions that need high speed and heavy workloads.
  - **Multi-cloud:** More than one public cloud provider; cost depends on which provider you run which workload on; control gets a bit complex because security must be managed on each provider separately; best for avoiding vendor lock-in and using the best service from each provider.
  - **Community:** Shared by several organizations of the same group with the same requirements; cost is shared like a public cloud; control is moderate because of industry laws; best for government, health, and financial institutions.
- **How to choose — ask three questions:**
  1. **What are your compliance and regulatory requirements?** Are you in a region or country with specific compliance rules? The three major ones in the industry are **GDPR** (for the European Union), **HIPAA** (for US healthcare), and **PCI DSS** (for the banking sector).
  2. **What is your budget and team capacity?** Can they even afford a private cloud? This gives a big clue whether they should buy a private cloud or go to a public cloud.
  3. **Do you have any existing on-premises infrastructure?** Many companies still have on-premises infrastructure and cannot shift 100% of their workloads to the public cloud. So you either modernize their infrastructure into a private cloud or create a hybrid cloud where some workloads stay on-premises.

**Important things to remember:**
- Five deployment models: public, private, hybrid, multi-cloud, community.
- Public = provider-owned, shared, cheapest, least control; best for startups and variable workloads; limited by data sovereignty laws.
- Private = own data center, full control, high capital cost, hard to scale.
- Hybrid = public + private connected by VPN or dedicated connection; sensitive data stays private, other apps go public.
- Multi-cloud = more than one public provider; avoids vendor lock-in and uses the best service from each, but needs skills for each provider and separate security.
- Community = shared by one industry/group (example: government cloud); shared cost, moderate control.
- Choosing questions: compliance (GDPR, HIPAA, PCI DSS), budget and team capacity, existing on-premises infrastructure.

**Example:** A bank keeps its financial data in a private cloud (unshared hardware) and runs its marketing and HR apps on the public cloud.

---

## 8. AWS Global Infrastructure Part I
**Duration:** 00:09:28 | **Video:** https://www.youtube.com/watch?v=3JIwK4N0V8c

**What this video is about:** The AWS global infrastructure hierarchy — Regions, Availability Zones, and data centers — how to read Region codes, and the four factors for choosing a Region.

**Key Points:**
- There are **three levels of the AWS infrastructure hierarchy**: Region → Availability Zone → data center. Everything you build on AWS sits inside this hierarchy.
- **Region:** A geographical location anywhere around the world.
- **Availability Zone (AZ):** A physically separate data center building (or group of buildings) inside a Region. A Region has multiple Availability Zones, and each AZ is physically separate from the other AZs.
- **Data center:** The actual facility where your servers, storage, and related networking equipment are installed.
- **What is an AWS Region?** A distinct geographical location containing a full cluster of AWS data centers. A Region contains various Availability Zones, and each AZ represents a specific data center.
- **How many Regions?** At the time of recording, there are around **39 live AWS Regions** — in the US, Europe, Asia, and South Asia, and other locations.
- **Each Region operates independently.** If one whole Region fails, another Region is completely separate from it — one Region going down has no effect on another Region. AWS Regions cover North America, South America, Europe, the Middle East, Africa, and Asia Pacific.
- **Region codes:** In the AWS console you do not see Region names; you see Region codes. Examples from the video:
  - **us-east-1** — US = United States, East = the location, 1 = the number; this is North Virginia, USA.
  - **us-west-2** — United States, West, number 2.
  - **ap-south-1** — AP = Asia Pacific, South = the location, 1 = the number; this is Mumbai.
  - **me-south-1** — ME = Middle East, South, 1.
  - **eu-west-1** — EU = Europe, West, 1.
  - There are more than 39 different Regions, and you can see each Region's code when you create your AWS account.
- **Important warning:** Always check which Region you have selected. If you create a service in ap-south-1 (Mumbai) and then change your Region to Ireland or somewhere else in Europe, that service will not show up — the service stays in the Region where it was created.
- **Four factors for choosing a Region:**
  1. **Latency and proximity:** Choose the Region where most of your customers are, so the server is closest to them and the response time is the best. (Latency means the delay in response — lower latency is better.)
  2. **Data residency and compliance:** Every country, state, and region has different laws and compliance rules. If a law says your data must stay in your own country, choose a Region in that country.
  3. **Service availability:** Not every service is available in every Region. When AWS launches a new service, it first puts it in one or two Regions; if the response is good, it then makes it available in all other Regions. So before using a service, check whether it is available in your selected Region.
  4. **Pricing:** Prices vary between Regions. Typically us-east-1, the oldest AWS Region, is the lowest in cost. Pricing depends on the Region you choose.
- **What is an Availability Zone?** One or more physically separate data center buildings within a Region. Each AZ is a name for a physical data center, and a Region has more than one AZ. One AZ can be in one city and another AZ in a different city — they can be in the same city or different cities, but they are physically separate from each other.
- **Each AZ has its own independent power supply, backup generators, cooling, and physical security.** AZs are connected through AWS's own private, dedicated, low-latency infrastructure.
- **Every Region has at least three Availability Zones**, so you can make your application highly available.
- **AZ naming example — Mumbai (ap-south-1):** This Region is used a lot in Pakistan because of low latency. ap-south-1 has at least three AZs. You take the Region code and add a, b, and c to it: ap-south-1a, ap-south-1b, ap-south-1c. "a" means building A in one city, "b" means building B in another city, and "c" means building C in a third city. The important point is that the network latency between them is very low — the connection is very fast — and they have independent power supplies and backups, so if one AZ goes down, the other AZs are still available.
- **Single AZ vs multi-AZ:** When you use the public cloud, always deploy your application in multiple Availability Zones.
  - **Example:** If you deploy your application in a single AZ and a natural disaster like a flood or a hurricane shuts down that data center, your application was hosted in only that one data center, so your application goes 100% down.
  - To avoid this, use **high availability**: deploy the same application in more than one (recommended three) Availability Zones. If one AZ goes down — for example, ap-south-1b — your application is still running in ap-south-1a and ap-south-1c. One failure means no impact. The video recommends three AZs so that even if two go down, you still have at least one left.

**Important things to remember:**
- Hierarchy: Region → Availability Zone → data center. Everything you build on AWS sits inside this hierarchy.
- Region = a distinct geographical location with a full cluster of AWS data centers. ~39 Regions at the time of recording; each Region operates independently.
- AZ = one or more physically separate data center buildings inside a Region. Each Region has at least 3 AZs. Each AZ has its own power, backup generators, cooling, and security.
- Region codes: us-east-1 (N. Virginia), us-west-2, ap-south-1 (Mumbai), me-south-1 (Middle East), eu-west-1 (Europe).
- AZ codes: Region code + a/b/c — for example, ap-south-1a, ap-south-1b, ap-south-1c.
- A service created in one Region does not appear in another Region — always check your selected Region.
- Four factors for choosing a Region: latency and proximity, data residency and compliance, service availability, pricing (us-east-1 is usually cheapest).
- Always deploy in multiple AZs for high availability — one AZ failure should mean no impact.

**Example:** An app in only ap-south-1b goes 100% down if that data center floods. The same app in ap-south-1a, 1b, and 1c keeps running when one AZ fails.

---

## 9. AWS Global Infrastructure Part II
**Duration:** 00:07:54 | **Video:** https://www.youtube.com/watch?v=okkd_JNN500

**What this video is about:** The two smaller parts of AWS global infrastructure — Edge Locations and Local Zones — what caching is, how CloudFront works, and when to use each one.

**Key Points:**
- In the last lecture we discussed Regions and Availability Zones. Along with those two big parts, there are two smaller parts: **Edge Locations** and **Local Zones**.
- **Edge Locations:** A small AWS facility — a small AWS data center — built around major cities. As of 2026, there are more than **600 Edge Locations in 90+ cities in 47+ countries**.
- An Edge Location is not a full Region and not a full Availability Zone. Like an AZ, it is a data center, but inside it you only have **caching** options — not the full compute, storage, and networking services of an AZ.
- **What is caching?** If you have data that you are accessing from a faraway server, caching means bringing that faraway data closer to you.
- **Main purpose of Edge Locations: content delivery with CloudFront.** CloudFront is a CDN (Content Delivery Network) that combines all these Edge Locations into one network and delivers cached data to you. It is also used by Route 53 (the AWS DNS service) and AWS Global Accelerator.
- **How Edge Locations work in practice (without CloudFront):** Suppose a server is hosted in Virginia, USA, and you are a user in Karachi or Lahore. If you access that website, it takes a long time to load because the data comes from far away.
- **With CloudFront:** The customer's origin server is still in Virginia, USA, and you are still in Karachi or Lahore. The first time, you feel a little slowness while the data is fetched from the origin server and delivered to you. But AWS also stores that data at the Edge Location nearest to you, so the next time you fetch the same data, it comes from your nearest Edge Location, not from the USA — and you get a much faster response.
- **Real-world example: Netflix.** Netflix has very long videos, seasons, and movies. How does it give you such a fast response? With the same Edge Locations. Many users fetch the same data from the origin server. The first time, a user gets a slow response, but the data is stored in an Edge Location for the next time. The next day, if you and I fetch the same data again, it is provided from our nearest Edge Location.
- **General rule:** When you load a website whose company is headquartered in the US and you still get a fast response, CloudFront is likely involved. As a freelancer, if a client's website is slow for international users, the big recommendation is to use CloudFront and its Edge Locations.
- **CloudFront also protects you from DDoS attacks** — Distributed Denial of Service attacks — where a very high volume of traffic is sent to your website and the website becomes slow. CloudFront protects you from these by default.
- **Local Zones:** Local Zones are more like Availability Zones and quite different from Edge Locations. Like an AZ, a Local Zone provides storage, networking, and compute services. The difference is that a Local Zone is a data center closer to big cities.
  - They are currently used a lot in major US cities like Los Angeles, Chicago, Dallas, and Boston.
  - They run real AWS compute services, just like Availability Zones, and their main purpose is **fast response (ultra-low latency)**.
  - **Gaming:** If your Availability Zone or server is very far from you, you feel a delay or lag in gaming. To reduce that lag, you fetch the server that is physically closest to you. A Local Zone provides that, giving you single-digit latency.
  - **Live video production:** If you are doing live video production and the audio and video are joined together, but the video arrives a little later or earlier than the audio, the whole video becomes useless because the audio and video are not properly in sync. Local Zones help avoid that delay.
  - **Financial institutions:** Banks and trading platforms need very fast speed — sub-millisecond latency, meaning latency even less than a millisecond. AWS introduced Local Zones to provide that fast connectivity to the physically nearest Availability Zone or Local Zone.
- **Summary table (from the video):**
  - **Region:** The biggest part, where your applications live; geographically independent.
  - **Availability Zone:** More than one AZ inside a Region; through AZs you achieve fault tolerance and high availability.
  - **Edge Location:** Caches your website or application content; installed in 600+ places.
  - **Local Zone:** Just like an Availability Zone — a city-level compute extension for ultra-low latency.

**Important things to remember:**
- Edge Location = a small AWS data center near major cities, used only for caching. 600+ Edge Locations, 90+ cities, 47+ countries (as of 2026).
- Caching = bringing faraway data closer to you so the next request is fast.
- CloudFront = AWS CDN that uses Edge Locations to deliver cached content; also used by Route 53 and Global Accelerator; protects against DDoS attacks by default.
- Local Zone = like an Availability Zone (full compute, storage, networking) but located closer to big cities for ultra-low latency.
- Use Local Zones for gaming (single-digit latency), live video production (audio-video sync), and financial/trading platforms (sub-millisecond latency).
- Full hierarchy: Region → Availability Zone → Edge Location / Local Zone. Regions are biggest, AZs give high availability, Edge Locations cache content, Local Zones give ultra-low latency near cities.

**Example:** A website hosted in Virginia, USA loads slowly for a user in Lahore the first time, but after CloudFront caches it at the nearest Edge Location, the same page loads fast on every later visit. Netflix works the same way.

---

## 10. AWS Free Tier and Account Setup
**Duration:** 00:09:05 | **Video:** https://www.youtube.com/watch?v=PYYbgvbQYXc

**What this video is about:** How to create a free AWS account step by step, and how to protect it from unexpected charges with a budget alert and MFA.

**Key Points:**
- Before doing any practical work in this course, you need your own AWS account. For first-time users, AWS offers a free tier account.
- To create a free tier account you need an email address that has never been used on AWS before, and a Visa or MasterCard with a small balance in it for verification.
- In the offer shown in this video, AWS gives $200 in credits: $100 is given when the account is created, and the next $100 is given after you complete certain activities (explained in Video 12). The account is valid for 6 months. If you do not want to continue after 6 months, the account is automatically disabled and closed, and you do not have to pay extra charges.
- The signup page asks for the root user email address and an AWS account name. The root user is the main user with the highest power in the account. The root user is created first, and then you can create other users and groups, so keep the root user secure.
- AWS sends an OTP (one-time password) to your email for verification. After that you set a strong root user password.
- AWS then asks whether you want the free plan or a paid plan — choose the Free Plan.
- Next you enter personal details: your name, phone number, country or region (for example Pakistan), address and postal code. The instructor recommends using the same address that is on your card, so the next step is easier.
- Then you add your card number. If the billing address on the card is different from the address you entered, you can add a new address; otherwise you can use the same address. AWS takes some time to verify the card.
- After activation, AWS sends a "Welcome to AWS" email, usually within a couple of minutes. From there you can open the AWS Management Console.
- **Budget alert (very important):** Before doing anything else, set up a budget so you know if you spend more than expected during practice. Go to Billing and Cost Management, open the Budgets dashboard, and create a budget using a template. Choose the "zero spend" budget, so you get an alert if your cost goes above $0. You can add up to 10 email addresses to receive the alert.
- **MFA for the root user:** The root user has full control of the account, so protect it with MFA (Multi-Factor Authentication). Search for IAM in the console and choose "Add MFA for Root User". Give your mobile device a name and select the Authenticator app option. Install an app such as Google Authenticator, Duo Mobile or Authy from the Play Store, scan the QR code shown on screen, and enter the two codes from the app to finish setup. After this, every login will ask for a code from your authenticator app.

**Important things to remember:**
- Never use an email address that is already registered on AWS for a new free tier account.
- A card is required even for a free account — it is used for identity verification.
- The root user has full power; never use it for daily work, and always enable MFA on it.
- Always set up a zero-spend budget alert right after creating the account, so an accidental charge is caught early.
- If you use a service beyond the free tier, delete it as soon as you are done, otherwise the budget alert is your warning.

---

## 11. AWS Shared Responsibility Model
**Duration:** 00:08:04 | **Video:** https://www.youtube.com/watch?v=QScpEZTdjq4

**What this video is about:** When you use any cloud provider (AWS, Azure or GCP), which security responsibilities belong to the provider and which belong to you, the customer.

**Key Points:**
- The model has two parts: **Security OF the cloud** and **Security IN the cloud**.
- **Security OF the cloud is AWS's responsibility.** AWS is responsible for the security of the hardware infrastructure and all the service layers through which it provides you services and instances.
- **Security IN the cloud is the customer's responsibility.** When you create a server, the security of its operating system, your application, your data, and your access controls — who has been given what access — is your responsibility.
- The instructor explains it with a building example: AWS is like the building owner, responsible for the whole building, its maintenance and upkeep. You are the tenant of one room in that building. What goes inside your room, and the security of that room — its locks, alarms and cameras — is your responsibility.
- **Customer-side responsibilities through IAM (Identity and Access Management):**
  - When you create an AWS account, a root account is created first. AWS and the industry recommend that you do **not** use the root account for daily use, and that you add Multi-Factor Authentication (MFA) to every account.
  - Create and manage IAM users. Give every person their own user account. It is not recommended to share one account between several users.
  - Give each user the **least privilege** — only the permissions they actually need. If someone only works with S3, give them only S3 permission; if someone only works with EC2, give them only EC2 permission.
  - Change your credentials, such as passwords, regularly, and keep MFA enabled on every account.
  - In a professional environment, keep auditing and access logging switched on through **CloudTrail**. (CloudTrail and auditing are covered in detail in upcoming lectures.)
- **Where do security breaches usually come from?** It is very unlikely that a security problem comes from AWS's own infrastructure. Most security issues come from the customer side — misconfigurations, open security policies, or credentials that were never rotated. Because of this, many accounts get compromised every day or month.
- A common example: many people expose their API keys or credentials on GitHub by mistake.
- When you learn to run EC2, do **not** leave SSH port 22 open to everyone (0.0.0.0/0) all the time, and do not give admin access to every user.
- **AWS-side IAM responsibilities:** AWS is responsible for keeping the IAM service itself secure and available, for properly enforcing and applying the policies it provides, and for maintaining all the infrastructure — hardware and network. AWS is also responsible for making sure its own employees do not have access to your credentials in plain text.
- The same kind of mistakes happen with S3: users give basic end users administrator access, which leads to hacking and compromised accounts.
- **Summary:** AWS keeps the infrastructure, hardware and network ready and available. Using that infrastructure — your data, your access and how you use it — is the customer's responsibility. IAM responsibilities like root access, least privilege, MFA and credential rotation belong to you.

**Important things to remember:**
- Security OF the cloud = AWS. Security IN the cloud = you.
- Never use the root account for daily work; use IAM users instead.
- Least privilege: give each user only the permissions their job needs.
- Enable MFA on every account and rotate passwords regularly.
- Never leave port 22 open to the whole internet, and never give admin access to basic users.
- Most cloud security incidents are caused by customer misconfigurations, not by AWS.

**Example:** AWS is the building owner; you are the tenant. AWS looks after the building, you lock your own room.

---

## 12. AWS Management Console Navigation
**Duration:** 00:09:12 | **Video:** https://www.youtube.com/watch?v=fPACM6TVXEA

**What this video is about:** A guided tour of the AWS Management Console — what each part of the home screen does — so you are not confused by everything shown there.

**Key Points:**
- This video uses the same free tier account created in the previous lecture. The console home screen already shows many things, and the video explains them one by one.
- **Recently visited:** Every service you visit in the console is added here. The most recent service is at the top and the oldest at the bottom, so you can quickly jump back to services you use often.
- **Applications:** If you create an application using tags or Systems Manager, all its resources are shown in this widget.
- **Welcome to AWS:** If you have a question, you can go here to get started with AWS certifications and training, and the AWS Builder Center, where you can visit blogs and learning resources.
- **AWS Health:** This gives you an overview of AWS outages, and tells you whether the infrastructure or services you have hosted on AWS are affected by an outage.
- **Cost and Usage:** Here you can see your credits — how much credit you have and until when the account and credits are valid.
- **Stay up to date:** If you already know AWS well and want to read advanced topics, you can visit the blogs here. They are free and useful for further learning.
- **AWS Explore:** This is very useful. It shows activities, and each activity has a reward. As mentioned in Video 10, AWS gives $100 on the spot and the second $100 after completing activities. Each completed activity earns you a $20 reward. For example, because the cost budget was created in the previous lecture, $20 was awarded for it.
- At the bottom of the screen there are more advanced sections: **Security** (shown in detail on a paid plan), **Latest announcements** (AWS news and updates) and **AWS blog posts** from the official website.
- **Trusted Advisor:** A service that gives you recommendations on how to manage your infrastructure better and keep your costs as low as possible. It is covered in detail in upcoming lectures.
- **Service search bar:** AWS has more than 200 services, so the search bar is very important. Just type the name of a service — for example EC2 or S3 — and it appears. If you do not remember the exact name but know the category, use the Services menu, where all services are listed by category. For example, under the Database category you can find RDS.
- **Regions:** Regions are very important because some AWS services change with the region. The instructor is in the Europe (Stockholm) region. If you create an EC2 server in one region and then change your region, you will not see that server unless you change the region back. So always double-check your region before doing any work.
- **Account details:** On the right side you can see your plan status — whether your free plan is active, how many credits are remaining and how many days are left. Below that you can find your account ID and account name. The account ID is auto-generated by AWS.
- **Tags:** Tags are an optional extra you can add to any service. They are used to label things — for example, whether a server is for the development, staging or production environment. Tags help you organise your infrastructure and understand its cost.
- **Resource Groups and Tag Editor:** Using tags, you can create resource groups. For example, if you have three types of infrastructure — development, staging and production — you can separate them into three resource groups, so you always know which service and infrastructure belongs to which group.
- **Amazon Q:** At the top of the console there is a purple icon for Amazon Q, AWS's AI chatbot. If you have a question after a lecture, ask Amazon Q first, because it has all the AWS documentation and can explain things and point you to the right documentation. For example, you can ask it to list your S3 buckets with the tag value "production". It gathers information from the AWS website and answers. In the demo, the account has no S3 buckets yet, so it correctly reports that it found none — but in a live account with the right permissions, it can list your resources for you.

**Important things to remember:**
- The console home screen is made of widgets: Recently visited, Applications, Welcome to AWS, AWS Health, Cost and Usage, AWS Explore, Security, announcements and blogs.
- Use the search bar when you know a service name; use the Services menu by category when you only know what kind of service you need.
- Always check your region first — resources created in one region are invisible in another.
- AWS Explore activities earn $20 rewards each, which unlock the second $100 of free tier credit.
- Tags (dev / staging / production) help you organise resources and track costs.
- Amazon Q is your first place to ask AWS questions — it can read the documentation and even list your resources if you have the right permissions.

---

## 13. Building a Career in Cloud Computing - Part I
**Duration:** 00:07:21 | **Video:** https://www.youtube.com/watch?v=GhzpsA7u-RI

**What this video is about:** What career and freelancing opportunities cloud computing offers, which skills you need, which portfolio projects prove your skills, and a simple career plan to follow.

**Key Points:**
- Cloud computing is a very advanced field, and along with learning it, it is important to understand what career opportunities it offers.
- **Jobs:** Once you understand AWS foundations and practise the skills while building evidence of your work, these jobs become available, depending on your location:
  - **Cloud Support / Cloud Help Desk:** Supporting customers with their cloud dashboards, cloud performance and different cloud operations.
  - **Junior and Senior Cloud Engineers:** Working with a cloud provider (AWS, Azure or GCP) to keep your company's applications live using different cloud services.
  - **Cloud Administrator and SysOps Engineers:** Almost the same idea — you are given environments on a cloud provider, or you create them yourself, and you give maximum help to your customers inside the cloud.
  - **Solutions Architect (Associate and Professional):** A more advanced role. After about 7 to 10 years of experience, you can apply for this. You design architectures in the cloud and on-premises, and you work on advanced topics such as how an architecture adapts to incoming load.
  - **DevOps Engineers and Platform Engineers.**
  - **Cloud Security Analysts:** Cloud also needs a lot of security, so there are different security fields and paths you can study.
- The common thing in all of these roles is that you need a basic to intermediate understanding of cloud computing.
- **Freelancing — starter gigs:** Some customers do not know how to set up an account or enable MFA, so you can help them with account setup, billing, working with EC2 servers, deployments, and creating SSL certificates. On S3, you can help someone who needs a static website, or who needs backups, snapshots and backup lifecycle management.
- **Freelancing — high-value services:** Monthly AWS health checks and security assessments, VPC design (deciding the network, IP addresses and layout for an application that will be deployed in the cloud), monitoring, logging, incident runbooks and handovers.
- **Migration:** Some customers still use on-premises servers. If they want to shift to the cloud, you can help them migrate their workloads from physical on-premises servers to cloud servers.
- **Portfolio:** To target all of this, you need a portfolio. Your portfolio projects should prove that you can actually do the work. Some basic projects suggested in this video are: a secure AWS account setup, an S3 static website, a 3-tier VPC design, EC2 and EBS snapshots, and operations, monitoring and cost review. Most of these topics are covered practically in detail in upcoming sections of this course.
- **Skills you must have alongside cloud:**
  - **Linux and networking:** You must know how to work in Linux, because EC2 and S3 work uses Linux a lot. You also need a basic understanding of networking, which becomes important in the VPC section. With good intermediate networking knowledge, you can excel in cloud much faster.
  - **Security best practices:** Least privilege, encryption and login security.
  - **Automation:** Creating simple automation scripts with Bash or Python.
  - **Infrastructure as Code (IaC):** Writing code to create infrastructure in AWS or any other cloud provider without going to the console — for example Terraform and AWS CloudFormation. You write the code once and can create the same infrastructure again and again.
  - **Operations:** Understanding logging, finding errors, debugging and incident management.
- **A practical career plan:** A simple, generic plan with clear steps:
  1. **Set a goal** — decide which kind of job you want to apply for.
  2. **Build evidence** — portfolio projects, practical implementations, and articles you write about your implementations.
  3. **Validate your skill** — once you have a good, practical portfolio, it is recommended (but optional) to get AWS certifications. There are foundational, associate, professional and specialty level certifications.
  4. **Outreach** — once you have completed these stages, start applying for jobs and start your freelance work.

**Important things to remember:**
- Every cloud role needs at least a basic to intermediate understanding of cloud computing.
- Solutions Architect is a senior role — it normally needs around 7 to 10 years of experience.
- Freelancing can start small (account setup, MFA, SSL, S3 websites) and grow into high-value work (VPC design, health checks, security assessments, migration).
- Your portfolio must prove you can do the work — projects, not just certificates.
- Linux, networking, security best practices, Bash/Python automation, Terraform/CloudFormation and operations skills make you stand out.
- Career plan order: set a goal → build evidence (portfolio) → validate with certifications (optional) → outreach and apply.

---

## 14. Introduction to EC2
**Duration:** 00:07:18 | **Video:** https://www.youtube.com/watch?v=7ig2QnXyPos

**What this video is about:** What EC2 is, its key features, what you can use it for, how it connects with other AWS services, and its lifecycle.

**Key Points:**
- **EC2 stands for Elastic Compute Cloud.** In easy words, EC2 is the same as a physical server you buy — it has a processor, RAM, storage and network attached to it. You also get extra options, such as attaching an SSD or a hard disk, or a private or public IP.
- You create an instance from the EC2 dashboard in the Management Console, using the orange "Launch instance" button. **Instances are region-dependent:** if you create an instance in one region, it will not show in another region, so always double-check your region.
- **The car rental example:** If you visit another city for tourism for 2, 3 or 5 days, it does not make sense to buy a car by paying the full price upfront. Instead, you rent a car. EC2 works the same way: it gives you a server according to your needs and charges you per hour. The more hours you use it, the more you pay.
- **Key features of EC2:**
  1. **Resizable capacity:** If your traffic is low or your project is small, use a small instance. If your project grows and you get more customers, you can increase the server, add extra resources, or create more servers.
  2. **Multiple instance types:** Different applications need different things. Some need high computing power, some need high memory, and some need high input-output storage access. AWS provides different instance types for all of these.
  3. **Full control:** You have configuration control from the operating system level to the software level. If you need custom operating system settings or a specific version of a software, you can do anything with that server.
  4. **Pay for what you use:** AWS bills you per hour. You pay only for the hours you use.
- **Use cases for EC2:**
  - **Web hosting:** Frontend, backend or full-stack applications.
  - **Application servers:** Web application backends and mobile application backends.
  - **Development and testing environments:** For example, a university final year project — the cost is very low, you can use it for a few hours and then delete it.
  - **Batch processing:** Tasks that are collected and processed batch by batch in professional life.
  - **Custom databases:** AWS also provides databases like RDS, but sometimes your application is not compatible with AWS databases, so you can host a database on EC2 yourself.
  - **Machine learning and data analysis:** You can run machine learning models using EC2's CPU and memory, and run different data analysis techniques.
- **How EC2 connects with other AWS services:** You can attach S3 storage to EC2, attach a relational database service (RDS), place it inside a Virtual Private Cloud (VPC), control access to it with IAM, and monitor everything happening on it with CloudWatch. All of these are discussed in upcoming lectures.
- **EC2 lifecycle:** Launch → Running → Stopped → (start again) → Terminated.
  - First the instance is **launched**, then it goes into the **running** state, which means you can connect to it and work on it.
  - If you want to close the server for a while, you can put it in the **stopped** state, and start it again later from the stopped state.
  - If you want to delete it, you **terminate** it at the end.
- **Billing and the stopped state (important):** When an instance is stopped, you stop paying the per-hour compute charge, but you still pay for the attached storage (EBS volumes) and any Elastic IP attached to it. Your cost only ends completely after termination, once you have also deleted the attached storage and released the public IP.
- On the EC2 dashboard you can filter instances by state — running, stopped or terminated — and launch a new instance from there.

**Important things to remember:**
- EC2 = Elastic Compute Cloud — a virtual server in the cloud with CPU, RAM, storage and network.
- EC2 is like renting a car: you pay only for the time you use it.
- Four key features: resizable capacity, multiple instance types, full control, pay for what you use.
- Instances are region-dependent — always check your region.
- Lifecycle: launch → running → stopped → terminated.
- Stopping an instance stops the compute charge, but storage charges continue. Terminate (and delete attached storage and IPs) to stop all charges.

**Example:** Renting a car for a short trip instead of buying one — that is exactly how EC2 charges you: only for the hours you use.

---

## 15. EC2 Instance Types and Selection Part I
**Duration:** 00:05:23 | **Video:** https://www.youtube.com/watch?v=wAQ4FtwgbAA

**What this video is about:** How EC2 instance types are named, and the main instance families — general purpose, compute optimized and memory optimized — and which workload each one suits.

**Key Points:**
- AWS provides the smallest instances as well as the largest. You should not create an instance so small that it cannot run your workload, and not so large that it costs you too much. You need to find the middle ground — the right size for your workload.
- **Naming convention:** Instance type names look confusing at first. Take the example **t3.micro**:
  - The first letter is the **instance family** — for example T, M, C, R, I, and many others.
  - After the family letter comes the **generation** — 1, 2, 3, and so on.
  - Then there is a dot, which is always there.
  - At the end is the **size**.
- **Sizes, smallest to largest:** nano, micro, small, medium, large, xlarge, 2xlarge — and nowadays AWS provides instances even larger than 2xlarge.
- **General purpose — T and M families (balanced workloads):**
  - **T family:** Best for development applications and testing at the lowest cost. It has the lowest price and is best for small tasks and development/test environments.
  - **M family:** Best for a web application or mobile application backend that receives proper traffic and needs to be stable. Where you have a balanced workload and steady traffic, the M family is best.
- **Compute optimized — C family:** C stands for compute optimized. You get much more CPU performance compared to memory — the number of CPU cores is higher compared to memory. Best for batch processing, gaming servers, media transcoding, simulations, or any application where the CPU is consistently used at 100%.
- **Memory optimized — R and X families:** You get much more RAM compared to CPU — the number of gigabytes of memory is much higher in comparison to the CPU. Best for:
  - Creating a relational database yourself,
  - Cache servers like Redis or Memcached,
  - Big data workloads,
  - Real-time analytics.
  - In short, any application that consumes a lot of memory.
- **Comparison table from the video:**
  - General purpose (T and M families) — balanced workloads: web apps, dev/test environments.
  - Compute optimized (C family) — high CPU: batch processing, gaming servers, simulations.
  - Memory optimized (R and X families) — high RAM compared to CPU: large databases, cache servers, big data workloads, analytics.

**Important things to remember:**
- Instance name format: family + generation + "." + size (for example, t3.micro — T family, 3rd generation, micro size).
- Size order: nano < micro < small < medium < large < xlarge < 2xlarge (and larger).
- T family = cheapest, best for dev/test. M family = balanced, best for stable web/mobile backends.
- C family = compute optimized (more CPU than memory). R and X families = memory optimized (more RAM than CPU).
- Always match the family to what your application uses most — CPU, memory, or a balance of both.

---

## 16. EC2 Instance Types and Selection Part II
**Duration:** 00:07:00 | **Video:** https://www.youtube.com/watch?v=vPvNZ37IKyw

**What this video is about:** The remaining EC2 families — storage optimized and accelerated computing — plus a 5-step framework for choosing the right instance, and how to check instance details in the console.

**Key Points:**
- **Recap of Part I:** Three main categories were covered — general purpose (M and T families), compute optimized (C family) and memory optimized (R and X families).
- **Storage optimized — I, D and H families:** Use these when your application needs very high disk throughput (high input/output to the disk). Practical examples: NoSQL databases like Cassandra or MongoDB, data warehousing like Hadoop, and applications like Elasticsearch. The rule is simple: when your application needs high disk I/O, use storage optimized.
- **Accelerated computing — P and G families:** These are mostly GPU-powered instances. Remember, a normal EC2 instance does **not** have a GPU attached — only a few families like P and G have a GPU. Use them for machine learning training, deep learning, 3D rendering or video encoding. For most standard workloads, GPU instances are not required.
- **The 5-step selection framework:**
  1. **Identify the bottleneck** — find out what your application needs most. Does it use the most CPU? The most RAM? The most disk? Or does it use everything in a balanced way?
     - High CPU usage → compute optimized (C family).
     - High RAM usage → memory optimized (R/X families).
     - High disk or IOPS → storage optimized (I/D/H families).
     - Balanced usage → general purpose (M and T families).
  2. **Pick the first instance** based on step 1.
  3. **Start small and monitor** — the first choice is not always the best choice, so monitor the instance you picked, especially if your project is important. Observe the logs and stats it generates — how much CPU and memory it is using. You can use Amazon Q to look at EC2 logs and overall working. From these stats you can find the right-sized instance, whether you need a larger or a smaller one.
  4. **Check on-demand pricing** of the instance you are considering before committing to it.
  5. **Consider Reserved Instances** for long-term use — they are better for the long term and are covered in the next lectures. For short-term needs, use Spot or On-Demand instead.
- **Real-world examples:** Web services → T or M series. Databases → memory optimized. Log-heavy or disk-heavy applications like Elasticsearch or Hadoop → storage optimized.
- **Family reference:** AWS shows a complete family reference — each family letter, its category, what it is best for and its main use cases.
- **AWS instance types page:** You can visit AWS's own instance types page for full information on every family and the newest instance types, because AWS keeps adding new ones. There is also an **HPC optimized** category, which you can explore on your own.
- **Checking instance details in the console:** In the EC2 console, under "Instances" in the left bar, there is an "Instance Types" option. Click it to see all instance types. You can filter by free tier — for example t3.small, t4g.small and t3.micro are in the free tier. For each type you can see how many vCPUs it has, its architecture (x86_64 or arm64), how much memory it has, how much storage is attached and whether it is SSD or HDD, and its network performance in gigabits.

**Important things to remember:**
- Storage optimized = I, D, H families — for high disk throughput (Cassandra, MongoDB, Hadoop, Elasticsearch).
- Accelerated computing = P and G families — GPU instances for ML training, deep learning, 3D rendering, video encoding.
- Most normal EC2 instances have no GPU.
- Selection framework: identify the bottleneck → pick a first instance → start small and monitor → check on-demand price → consider Reserved for long-term use.
- In the console, EC2 → Instance Types lets you compare vCPUs, architecture, memory, storage type and network performance, and filter by free tier.
- AWS also has an HPC optimized category, and new instance types are added over time — check the AWS instance types page for the latest list.

---

## 17. EC2 Pricing Models Part I
**Duration:** 00:05:48 | **Video:** https://www.youtube.com/watch?v=zK0bWpuD33I

**What this video is about:** The three main EC2 pricing models — On-Demand, Reserved and Spot — how much each can save you, and which workload each one suits.

**Key Points:**
- EC2 charges per second or per hour. If you choose the right pricing model, you can save a lot of cost. If you choose the wrong one, you can face a lot of loss.
- **1. On-Demand Instances:**
  - No long-term commitment. You are charged per second (with a minimum of 60 seconds) and the rate is shown per hour when you select an instance.
  - The analogy used in the video: it is like a taxi with no contract — when you need it, you call it, pay for the distance you travel, and close it.
  - Best for: development, testing, unpredictable loads, and new projects.
- **2. Reserved Instances (RIs):**
  - You can save **up to 72%** compared to On-Demand.
  - For workloads you are 100% sure will always run on EC2, you make a contract with AWS in advance for **1 year or 3 years**.
  - The analogy: a gym membership. If you know you will go to the gym for the next 6 or 12 months, you make a contract in advance, pay in advance, and get a big discount. In the same way, you pay upfront in AWS and get savings.
  - Two types of Reserved Instance plans:
    - **Standard:** You select one instance type and you use only that instance in your reservation. Discount is about **72%**.
    - **Convertible:** If your workloads are a little unpredictable and you are not sure which instance type is best, you can change the family, operating system or type of the instance. Discount is about **54%** — less than Standard, because you get flexibility.
  - These discount numbers can change over time, so always check the updated values.
  - Best for: workloads that run 24x7, all year long.
- **3. Spot Instances:**
  - You can save **up to 90%** of the cost.
  - The analogy: a standby airline ticket — it can be very cheap, but you may or may not get it.
  - AWS gives you Spot Instances when it has spare capacity available. But AWS can take those instances back from you at any time — you get a warning of only **2 minutes** before AWS terminates your instance.
  - Best for: batch jobs, big data, or fault-tolerant workloads — workloads where it does not matter for your business if they are terminated and run again.
  - **Never** run databases or production-heavy systems on Spot Instances, because if such workloads are deleted, your business can suffer a big loss.
- **Summary table from the video:** Each pricing model has a different saving, flexibility, risk/trade-off and best use case.
- **Overall rule:** Start with On-Demand. If you have predictable, long-term workloads, move to Reserved Instances. If you have fault-tolerant or batch workloads where termination and re-running causes no loss to your business, use Spot Instances.

**Important things to remember:**
- On-Demand = no commitment, pay per second/hour — best for dev/test, unpredictable loads, new projects.
- Reserved Instances = 1-year or 3-year commitment, up to 72% saving — best for steady 24x7 workloads.
- Standard RI ≈ 72% discount, fixed instance type. Convertible RI ≈ 54% discount, can change family/OS/type.
- Spot Instances = up to 90% saving, but AWS can terminate them with only a 2-minute warning.
- Never run databases or production systems on Spot Instances.
- Discount percentages change over time — always check the current values on AWS.

**Example:** On-Demand is like a taxi with no contract; Reserved is like a gym membership paid in advance; Spot is like a standby airline ticket — very cheap, but not guaranteed.

---

## 18. EC2 Pricing Models Part II
**Duration:** 00:07:34 | **Video:** https://www.youtube.com/watch?v=wWN3BzZwRjs

**What this video is about:** The fourth pricing model — Savings Plans — how to combine all four pricing models for different workloads, a real cost comparison, and five cost-optimization strategies.

**Key Points:**
- **Savings Plans** are the last pricing model. Unlike Reserved Instances, they do not lock you to one instance type.
- **How Savings Plans work:** You commit to a fixed hourly spend (for example, $X per hour) for 1 year or 3 years, and in return you get a large discount — around 66% to 72%.
- **Difference from Reserved Instances:** With a Reserved Instance, the instance type you select cannot be changed. A Savings Plan applies across instance types, so you are not locked to one type.
- **Two types of Savings Plans:**
  - **Compute Savings Plans:** You can use any EC2 instance, Fargate or Lambda, in any region, any family and any size. Discount is about **66%**.
  - **EC2 Instance Savings Plans:** You commit to a single region and a single instance family, but you get flexible sizes and flexible operating system options. Discount is about **72%**.
  - These numbers are as given in the recording and may be updated in future.
- **Combining the pricing models — which model for which workload:**
  - A web server that runs 24x7, 7 days a week, 365 days a year → **Reserved Instances**.
  - Batch jobs that can be interrupted without any loss to the business → **Spot Instances**.
  - Instances needed only during business hours for development or testing → **On-Demand**. Delete them after business hours and create them again before business hours start.
  - A new business whose workloads are still starting out and are expected to grow → **Compute Savings Plan**, because it stays flexible as workloads evolve.
- **Cost comparison example (m5.large, as per the recording):**
  - On-Demand: about **$841 per year**.
  - Reserved, 1 year: about **$496 per year** — almost **41% saving**.
  - Reserved, 3 years, all upfront: about **$310 per year** — about **63% saving**.
  - Spot: about **$263 per year** — about **69% saving**, but Spot instances can be interrupted at any time.
- **Five cost-optimization strategies:**
  1. **Right-size before committing:** Always monitor the instance you selected first. Only when you are 100% sure the instance is the right fit should you reserve it or buy a Savings Plan for it, so you actually get the savings.
  2. **Use AWS Cost Explorer:** A very good service that gives you automated, data-driven recommendations on where you can reduce cost according to your usage, along with best practices.
  3. **Stop unused instances:** A big problem in the industry is that people leave unused instances running. If you have development or test instances that are only used in business hours, stop or delete them after hours and create them again the next day. For example, if your business day is 10 hours, the instance runs for 10 hours and is off for the remaining 14 hours — a huge saving.
  4. **Auto Scaling and Spot Instances:** When you have a good application or website, use Auto Scaling. With less traffic, use fewer instances; when traffic increases — for example during a sale — Auto Scaling increases the number of instances. Auto Scaling is covered in detail in upcoming lectures. You can also add Spot Instances into Auto Scaling for workloads that can be interrupted without business loss.
  5. **Quarterly pricing reviews:** Even when you have the best-suited instance, always do quarterly, half-yearly or annual cost reviews, and check whether AWS has new recommendations that can reduce your cost further.
- **Final reference table:** The video ends with a complete pricing model table covering On-Demand, Reserved, Spot and Savings Plans — how much discount each can give, how much commitment each needs, and which ones can be interrupted and which ones cannot.

**Important things to remember:**
- Four pricing models in total: On-Demand, Reserved Instances, Spot Instances, Savings Plans.
- Savings Plans commit to an hourly spend for 1 or 3 years, not to a specific instance type.
- Compute Savings Plans ≈ 66% discount (any EC2/Fargate/Lambda, any region, family, size). EC2 Instance Savings Plans ≈ 72% discount (one region, one family, flexible size and OS).
- Always right-size and monitor first, then commit — never reserve an instance you have not tested.
- Use Cost Explorer for data-driven cost recommendations.
- Stop or delete unused instances after business hours; use Auto Scaling with Spot for interruptible workloads.
- Do a cost review every quarter (or at least twice a year).

**Example:** For an m5.large running all year — On-Demand $841, Reserved 1-year $496 (41% saving), Reserved 3-year $310 (63% saving), Spot $263 (69% saving, but interruptible).

---

## 19. Security Groups and Network Access Part I
**Duration:** 00:07:54 | **Video:** https://www.youtube.com/watch?v=cRndOfIEkh0
**What this video is about:** How to control which traffic can reach your EC2 instance and which traffic can leave it, using security groups — the virtual firewall of EC2.

**Key Points:**
- A security group is a virtual firewall for EC2 instances. It controls inbound (incoming) and outbound (outgoing) traffic.
- A firewall decides which traffic is allowed to come into a computer and which traffic is allowed to go out. Windows, macOS and Linux all have a basic firewall built in.
- Inbound rules control traffic coming from an external network into your instance. Outbound rules control traffic going from your instance out to an external network.
- Every inbound rule has three main parts:
  - **Protocol** — the type of traffic. The three main ones are TCP, UDP and ICMP.
  - **Port** — the specific "door" through which traffic is allowed. Common ports: HTTP 80, HTTPS 443, SSH 22, MySQL 3306, RDP 3389.
  - **Source** — where the traffic comes from, usually an IP address or range.
- By default, when you create an EC2 instance, **all inbound traffic is denied**. Nothing can come in unless you allow it.
- By default, **all outbound traffic is allowed**. You can change this and deny all, then open only the ports you need, one by one. Some companies do this because they do not want their data to leave the network.
- Web servers are usually open to everyone, so HTTP (80) and HTTPS (443) use source `0.0.0.0/0` (anywhere). SSH (22) should only be open to your own computer, not to everyone.
- The video shows creating a security group in the AWS Console: EC2 → Security Groups → Create security group. Give it a useful name (the example is "SSH Inbound Security Group"), select the default VPC, then add an inbound rule.
- For a standard service, pick it from the list (SSH, HTTP, HTTPS) and the protocol and port are filled in automatically — SSH is TCP, port 22. For your own application, use Custom TCP and enter your own port range.
- You can add a description to a rule, and add tags — for example a tag with key `Environment` and value `Dev`. Tags help you organise resources properly in a professional environment.
- Security groups have stateful behaviour, which is explained in the next video.

**Important things to remember:**
- Security group = virtual firewall for EC2; it controls inbound and outbound traffic.
- Default inbound = deny all; default outbound = allow all.
- Inbound rule = protocol + port + source.
- HTTP = 80, HTTPS = 443, SSH = 22, MySQL = 3306, RDP = 3389.
- Never open SSH (22) to `0.0.0.0/0` in a real setup — allow only your own IP.
- Use meaningful names and tags for your security groups.

**Example:** A web server security group allows HTTP (port 80) and HTTPS (port 443) from anywhere (`0.0.0.0/0`), and SSH (port 22) only from the admin's own computer.

---

## 20. Security Groups and Network Access Part II
**Duration:** 00:07:38 | **Video:** https://www.youtube.com/watch?v=xLdiF7DwzF0
**What this video is about:** The stateful behaviour of security groups, the three main protocols (TCP, UDP, ICMP), port ranges, using a security group as a source, and best practices.

**Key Points:**
- **Stateful behaviour** means the security group remembers the traffic you allowed. If you add an inbound rule, you do NOT need to add the matching outbound rule — the return traffic is automatically permitted. It works the other way too: if you add an outbound rule, the matching inbound reply is automatically allowed.
- Example: if you open inbound port 80 (HTTP) for your web server, you do not need to open outbound port 80. The security group remembers that the request came in on port 80 from that source, and lets the reply go back out to the same source.
- This saves you from adding duplicate rules in both directions.
- The three main protocols:
  - **TCP (Transmission Control Protocol)** — use it when traffic must reach its destination reliably and in order. Examples: HTTP, HTTPS, SSH.
  - **UDP (User Datagram Protocol)** — use it when you need a fast connection and do not mind if some packets are lost. Examples: live streaming, peer-to-peer gaming.
  - **ICMP (Internet Control Message Protocol)** — used only to test the connection between network devices (like ping) or to share error messages between them.
- In a rule you can specify a single port (for example 22), a port range (for example 8000–9000), or all ports.
- **Source and destination:** the source can be a single IP address, a whole network using a CIDR block, or — a very useful feature — another security group. Instead of writing an IP, you add the other security group's ID as the source.
- Example: to let your backend servers talk to your database server, allow traffic from the backend's security group in the database's security group. Every server in the backend security group is then allowed, no matter how many there are, and you never have to list their IPs one by one.
- **Best practices:**
  - Use least privilege — open only the ports and protocols you actually need. If you need only SSH, open only port 22; if you need only HTTP, open only port 80.
  - Give security groups meaningful names so their purpose is clear later, for example "Web Server Public" or "Database Private".
  - Before you add or delete a security group, think about the other security groups and connections linked to it. Deleting one can break connections; creating one can allow extra traffic that harms your server or network.
- **Troubleshooting checklist:**
  - Website not loading? Check the inbound rules for TCP ports 80 and 443. Websites usually allow source `0.0.0.0/0` (anywhere, no restriction).
  - Cannot SSH into your server? Check that port 22 is allowed as an inbound rule in its security group.

**Important things to remember:**
- Security groups are stateful — an inbound rule automatically allows the matching outbound reply, and vice versa.
- TCP = reliable and in order (HTTP, HTTPS, SSH); UDP = fast, some loss is okay (streaming, gaming); ICMP = connection testing and errors (ping).
- A security group itself can be used as a source — best for backend-to-database traffic.
- Least privilege: open only what you need, nothing extra.
- Meaningful names like "Web Server Public" and "Database Private" save confusion later.
- Website down? Check ports 80/443 inbound. SSH failing? Check port 22 inbound.

**Example:** A database security group allows MySQL (port 3306) only from the security group of the backend servers, instead of from a list of IP addresses — so new backend servers are allowed automatically.

---

## 21. Key Pairs and Instance Access
**Duration:** 00:16:15 | **Video:** https://www.youtube.com/watch?v=IuK8wF7yK8w
**What this video is about:** What key pairs are, why EC2 uses them instead of passwords, how to create them in the AWS Console and with PuTTYgen, and how to connect to Linux and Windows instances.

**Key Points:**
- A key pair is a pair of two related cryptographic keys: a **public key** and a **private key**.
- The public key is like a lock — you can share it with anyone, and it is stored on the server. The private key is like the key that opens that lock — it stays with you, and keeping it safe is your responsibility.
- With key pairs you do not need a password to log in, so there is no password to guess and no brute-force attack on a password is possible. Key pairs are more secure than passwords.
- **Key types:** RSA is the most widely used in the industry; ED25519 is newer, smaller and more efficient.
- **File formats:** `.pem` is used on Linux, macOS and the AWS CLI. `.ppk` is used on Windows with PuTTY.
- When you create a key pair in the AWS Console, AWS keeps the public key and gives you the private key to download. **The private key is downloaded only once.** If you lose it, it cannot be recovered — you will have to create a new key pair.
- **Storing the private key safely:** keep it in a secure folder on your laptop that only you can access. On Linux and macOS, set its permissions to `400` (read-only for the owner). Never upload a private key to a GitHub repository. A password manager is a good place to store it.
- **Connecting from Linux/macOS/CLI:** first set the permission with `chmod 400 key.pem`, then connect with SSH using the `-i` option to point to the private key, for example `ssh -i key.pem ec2-user@<public-ip>`.
- **Usernames depend on the operating system:** Amazon Linux uses `ec2-user`, Ubuntu uses `ubuntu`. The username is shown under the AMI when you select it.
- On your first connection you will be asked to confirm the host fingerprint — type `yes` and you will be connected.
- **Connecting from Windows with PuTTY:** download PuTTY from putty.org. Enter the instance's public IP, go to Connection → Data and enter the username, then go to Connection → SSH → Auth and select your private key file. Note that PuTTY only supports `.ppk` format, not `.pem`.
- **Creating a key pair with PuTTYgen (on your own Windows machine):** open PuTTYgen, keep the default RSA type and 2048 or 4096 bits, click Generate and move the mouse over the blank area to create randomness. You can add an optional passphrase to encrypt the private key. Then save the public key and save the private key — PuTTYgen saves the private key in `.ppk` format. The keys look like random gibberish text if you open them in Notepad.
- **Creating a key pair in the AWS Console:** EC2 → Key Pairs (left sidebar, or search "Key Pairs") → Create key pair → give it a name, choose RSA, choose `.pem` format → Create. Only the private key file is downloaded.
- **Public IP and Elastic IP:** by default, every EC2 instance gets a public IP address automatically. If you stop and start the instance, that default public IP can change. An **Elastic IP** is a static public IP address that stays attached to your resource until you delete it. You can allocate one from EC2 → Elastic IPs and associate it with an instance, but most of the time the automatic public IP is enough.
- **Connecting to a Windows instance with RDP (Remote Desktop):** use the Remote Desktop app built into Windows. Enter the public IP, and use the username `Administrator`. To get the password, go to the instance → Actions → Security → Get Windows Password, upload your private key file, and click Decrypt Password. Windows encrypts the password with the public key, so only your private key can decrypt it. Copy the password, paste it in RDP, confirm the connection, and you are in.

**Important things to remember:**
- Public key = lock (on the server, shareable); private key = key (with you only, keep it secret).
- No password is needed with a key pair — this removes password guessing attacks.
- RSA = most common; ED25519 = modern and efficient. `.pem` = Linux/macOS/CLI; `.ppk` = PuTTY on Windows.
- The private key downloads only once — lose it and you must make a new key pair.
- Linux/macOS: `chmod 400 key.pem`, then `ssh -i key.pem username@public-ip`.
- Amazon Linux username = `ec2-user`; Ubuntu username = `ubuntu`; Windows RDP username = `Administrator`.
- Never put a private key in a GitHub repo.
- A default public IP can change after stop/start; an Elastic IP stays the same.

**Example:** To connect to an Amazon Linux instance from the terminal: `chmod 400 my-key.pem` and then `ssh -i my-key.pem ec2-user@54.123.45.67` (replace with your own key name and public IP). On first connect, type `yes` to accept the fingerprint.

---

## 22. EC2 Instance Lifecycle
**Duration:** 00:08:24 | **Video:** https://www.youtube.com/watch?v=MbHfy2cbl2M
**What this video is about:** The states an EC2 instance passes through from creation to deletion — pending, running, stopping, stopped, hibernate, reboot and terminated — and what each state means for your data and your bill.

**Key Points:**
- **Pending (provisioning):** the state right after you create an instance. The operating system is starting, IP addresses are being attached, and all the parts are being connected. Once everything is ready and the OS has started, the instance moves to running.
- **Running:** the instance is up and working. From here you can stop it, reboot it, hibernate it or terminate it.
- **Stopping → Stopped:** when you stop an instance, it first shows "stopping" while the OS shuts down gracefully and all processes stop. Then it is "stopped". You can start a stopped instance again later — it is the same instance with the same data.
- **Billing while stopped:** when an instance is stopped, you stop paying for compute. But you keep paying for anything still attached to it, such as an Elastic IP address or EBS storage volumes. So if an instance stays stopped for 2 hours, you pay no compute cost for those 2 hours, but you still pay for the attached storage and IP.
- **Public IP after stop/start:** when you start a stopped instance again, its public IP address may change (unless you use an Elastic IP).
- **Stop vs Hibernate:** the difference is what happens to the RAM.
  - **Stop:** the RAM is completely cleared. Any temporary data in memory is lost. The OS shuts down fully, and when you start again it does a fresh boot — just like shutting down your laptop.
  - **Hibernate:** the RAM data is saved to storage. The OS is not fully shut down, and when you start again it continues from where you left off — just like closing the lid of your laptop.
- **Reboot:** restarting the instance, the same as restarting your laptop. The instance stays the same and keeps its data.
- **Terminate (terminated):** permanent. When you terminate an instance, everything shuts down and the instance goes into the terminated state. You cannot restart, reboot or stop it afterwards, and you cannot get the same instance, data or IP addresses back — you must create a new instance.
- **What termination deletes:** the root volume attached to the instance is deleted by default, unless you change that setting in the advanced settings ("Delete on termination"). Additional EBS volumes are deleted only if you chose that option for them. If the instance has instance store storage, it is deleted automatically and its contents are always lost.
- **Hibernate must be enabled at launch:** you cannot hibernate an instance directly unless you enabled the hibernate option when you launched it. In the launch screen, the hibernate option is off by default. If you try to hibernate an instance that was not configured for it, you get an error like "Failed to hibernate the instance — this instance can't be hibernated because it was not configured at launch".
- The video shows this practically in the console: stop an instance (with a confirmation), reboot one, try hibernating one that was not configured for it (error), and terminate one directly from the running state — after which it shows "shutting down" and then "terminated".

**Important things to remember:**
- Lifecycle order: pending → running → (stopping → stopped → running again) or → terminated.
- Stopped = no compute charges, but EBS storage and Elastic IP charges continue.
- Stop clears the RAM and does a fresh boot; hibernate saves the RAM to disk and resumes where you left off.
- Hibernate must be turned on when the instance is launched — you cannot add it later.
- Terminate is permanent: the instance, its root volume (by default) and any instance store data are gone for good.
- Always double-check you are terminating the right instance before confirming.

**Example:** Stopping your laptop is like the Stop state — everything in memory is gone and it boots fresh. Closing the laptop lid is like Hibernate — when you open it, everything is exactly where you left it.

---

## 23. Launching Linux EC2 Instance
**Duration:** 00:09:40 | **Video:** https://www.youtube.com/watch?v=YeRWeN9SeSI
**What this video is about:** Launching a Linux EC2 instance step by step in the AWS Console — from choosing the region and AMI to the key pair, security group, storage, and checking that it is running.

**Key Points:**
- First open the EC2 dashboard in the AWS Console (search "EC2" if it is not visible) and **check your region first**. The instructor is in the Europe (Stockholm) region, called EU North-1.
- Go to Instances on the left side, then click **Launch instance** in the top-right corner.
- **Name:** give the instance a name first.
- **AMI (Amazon Machine Image):** an AMI is an image of an operating system that already has some libraries and settings configured. Using an AMI, you can start working in 30 seconds to 1 minute, instead of installing an OS yourself and waiting 15–30 minutes. AMIs are covered in detail in a later video. For now the instructor uses the Amazon Linux AMI (the first option, Amazon Linux 2023). Each AMI has a description and different versions — read it to check it fits your work.
- **Check the username for your AMI:** every AMI already has a user created for accessing it. Amazon Linux uses `ec2-user`; if you choose Ubuntu, the username is different (`ubuntu`). Always check the username and version when you pick an AMI.
- **Instance type:** the instructor uses `t3.micro`, which is good for a balanced testing environment and is Free Tier eligible. The course tries to use only Free Tier eligible things so you do not pay anything extra.
- **Key pair:** select an existing key pair or create a new one from the launch screen. Give it a name, choose RSA (the most common type in the industry; ED25519 is the other option), and choose `.pem` format. When you create it, the private key file downloads automatically and the key pair is selected for the instance.
- **Network settings:** AWS creates some VPCs and subnets for you by default when you create an account. For now use the default VPC. **Auto-assign public IP** should be on, because you will access the instance through its public IP.
- **Firewall / security group:** select the security group created in the earlier video — "SSH Inbound Security Group" (port 22). You can attach more than one security group to an instance, but one is enough here.
- **Configure storage:** the default is 8 GB of gp3 storage. Storage is covered in detail in later videos; for now keep 8 GB.
- **Delete on termination:** if this is set to Yes in the advanced settings, the storage is deleted together with the instance when you terminate it. The instructor recommends leaving it as Yes (the default) so you do not keep paying for storage after deleting the instance.
- **Advanced details / user data:** this is where you can put a first-time script or command that runs when the instance first starts, or upload a Linux script file. The instructor skips it for now; most of the other advanced options are not used in this course.
- **Summary panel:** on the right side you can review everything before launching — the OS image (Amazon Linux 2023), the instance type (t3.micro), the security groups and the storage. Then click Launch instance.
- After launching, the console shows "Successfully initiated the launch of instance" with the instance ID. Go to Instances to see it: it shows as running, with status checks (initialization) that turn successful after a short time.
- Clicking the instance shows a detailed overview at the bottom, including the **public IPv4 address** and the **private IPv4 address**. The public IP is for access from the internet; the private IP is for communication inside your VPC.
- From the **Instance state** button (top right) you can stop, reboot or terminate the instance. Stopping may change the public IP, but does not delete the storage. Terminating deletes the instance, its public IP, and — because Delete on termination is Yes — its storage too.
- **Cost warning:** delete the things you create in these lectures as you go along, so you get practice creating them and you do not get charged extra.

**Important things to remember:**
- Always check the region before launching — the instructor uses EU North-1 (Stockholm).
- AMI = a ready-made OS image with libraries and settings already configured; it saves the 15–30 minutes of a manual OS install.
- Launch steps in order: name → AMI → instance type (t3.micro, Free Tier) → key pair (RSA, .pem) → network settings (default VPC, auto-assign public IP) → security group (SSH, port 22) → storage (8 GB gp3, delete on termination = Yes) → review the summary → launch.
- The username depends on the AMI: Amazon Linux = `ec2-user`, Ubuntu = `ubuntu`.
- User data = a script that runs the first time the instance starts.
- After launch, check the instance is running and note its public IPv4 and private IPv4 addresses.
- Delete practice instances after use to avoid extra charges.

**Example:** Launch summary for this video — Amazon Linux 2023 AMI, t3.micro instance type, RSA key pair (.pem), default VPC with auto-assign public IP, "SSH Inbound Security Group", 8 GB gp3 storage with delete on termination enabled.

---

## 24. Introduction to Linux Operating System Part I
**Duration:** 00:07:40 | **Video:** https://www.youtube.com/watch?v=m0oxSn0TpCg
**What this video is about:** What Linux is, why it is the main operating system in the cloud, its distributions, the terminal and Bash shell, and the Linux folder structure.

**Key Points:**
- An **operating system** is a software layer that sits between you and the applications you use, and the computer hardware. The OS runs on the hardware, you install applications inside the OS, and then you use those applications.
- The three main operating systems are Linux, Windows and macOS. Most cloud providers and most web servers use Linux.
- **Linux** is a powerful open-source operating system used by millions. Open source means it is free to use, you can view its code, and you can change it to fit your needs.
- Linux is used in almost 90% of servers, by all the major cloud providers (AWS, Azure, GCP), in supercomputers, and even in Android phones, which use the Linux kernel.
- **Why Linux in the cloud:** lower cost (no licence cost because it is open source), higher reliability (the kernel is very stable, so you get fewer issues), greater control (you can change almost anything), and a huge ecosystem with a lot of support. Most common applications — like the Nginx web server, the MySQL database and the Redis cache — are highly supported on Linux.
- You will usually hear the names of Linux **distributions** rather than just "Linux": **Amazon Linux** (used a lot in AWS, and used in the last video), **Ubuntu**, **Red Hat** (a paid enterprise Linux, widely used by large companies; it also provides a free version, CentOS) and **Debian**. Underneath, Linux is almost the same in all of them — which distribution fits you best depends on your use and requirements.
- Linux is used through a **terminal** and the **Bash shell**. The terminal is a black screen you interact with using the keyboard, not the mouse as in Windows or macOS. You type commands in the terminal to move between directories, move files and create files.
- **Reading the terminal prompt:** in `ec2-user@ip-10-0-1-25:~$`, `ec2-user` is the username, `@` separates the username from the hostname, the hostname (here something like `ip-10-0-1-25`) is the name of the computer, which can be resolved to its IP address, and `~` shows the current directory (your home directory). When you change directory, the prompt shows the new directory.
- **Linux folder structure** (the folders you need to know):
  - `/` — the root directory, the top of everything.
  - `/bin` — user binaries: your basic commands.
  - `/boot` — boot loader files. Do not change this folder much; it holds the files Linux needs to boot.
  - `/dev` — device files, for devices you attach such as USB drives.
  - `/etc` — system configuration files. When you install an application or the system, its configuration files mostly live here.
  - `/home` — every user's personal folder lives here.
  - `/lib` — essential system libraries that commands and applications need to run.
  - `/usr` — user programs and applications. A user's own commands are in `/usr/bin`, and system commands are in `/sbin` (system binaries).
  - `/var` — variable data, data that changes often.
  - `/tmp` — temporary files.
- The video ends by asking you to go through this whole folder tree once again so you understand what each folder is used for — it will make sense on its own once you start using Linux.

**Important things to remember:**
- OS = the software layer between the user/applications and the hardware.
- Linux = free, open source, stable, used in ~90% of servers and by AWS, Azure and GCP.
- Cloud reasons: lower cost, higher reliability, greater control, huge ecosystem (Nginx, MySQL, Redis).
- Distributions: Amazon Linux, Ubuntu, Red Hat (paid, enterprise; CentOS is its free version), Debian — same Linux underneath.
- Terminal + Bash shell: you work by typing commands, not by clicking with a mouse.
- Prompt format: `username@hostname:current-directory$` — for example `ec2-user@ip-10-0-1-25:~$`.
- Key folders: `/` root, `/bin` commands, `/boot` boot files, `/dev` devices, `/etc` config files, `/home` user folders, `/lib` libraries, `/usr` user programs, `/var` changing data, `/tmp` temporary files.

**Example:** The prompt `ec2-user@ip-10-0-1-25:~$` tells you three things at a glance: you are logged in as `ec2-user`, on the host `ip-10-0-1-25`, and you are in your home directory (`~`).

---

## 25. Introduction to Linux Operating System Part II
**Duration:** 00:17:24 | **Video:** https://www.youtube.com/watch?v=2jIKjBQyy9U
**What this video is about:** Hands-on basic Linux commands on a real EC2 instance — file management, viewing file contents, package management, sudo and root, user management, and file permissions.

**Key Points:**
- The instructor connects to the EC2 instance from the AWS Console using the **Connect button** — a third, easier way to connect, besides SSH from the CLI and PuTTY. It connects through the public IP, and no private key is needed because AWS already has the keys.
- `whoami` tells you which user you are connected as.
- **File management commands:**
  - `mkdir` — create a directory. Example: `mkdir cloud-course` creates a folder called `cloud-course`.
  - `ls` — list files and folders. `ls -la` also shows hidden files and folders.
  - `mkdir -p` — create nested folders in one command, for example `mkdir -p nest1/nest2/nest3` creates nest1, and inside it nest2, and inside that nest3.
  - `touch` — create an empty file, for example `touch file.txt`.
  - `nano` — edit a file in a simple text editor. The instructor writes "Hi, my first time using Linux" in the file, then saves with Ctrl+X, then Y, then Enter.
  - `cat` — show the whole contents of a file, for example `cat file.txt`.
  - `cp` — copy a file. `cp file.txt cloud-course/` leaves the original where it is and puts a copy in the folder. `cp` can also rename: `cp file.txt file2.txt` creates a copy with the new name.
  - `mv` — move a file (like cut and paste), for example `mv file.txt nest1/` moves it into nest1. `mv` can also rename: `mv file2.txt file-new.txt` changes the name of the same file.
  - `cd` — change directory, for example `cd nest1`.
  - `rm` — delete a file, for example `rm file-new.txt`.
  - `rm -r` — delete a folder and everything inside it. The `-r` means recursive: the command applies to every folder and file inside. Use it carefully — in the video it deletes nest2 and nest3 together. (The transcript ends mid-sentence here, during the file permissions part, so the final chmod/chown examples are only partly covered — see the note below.)
- **Viewing file contents:**
  - `less` — shows a file page by page, one screen at a time. Press Enter to go to the next section and `q` to exit. Useful for large files that do not fit on one screen.
  - `head -n 10 file` — shows only the first 10 lines of a file.
  - `tail -n 10 file` — shows only the last 10 lines. Change the number after `-n` to see more or fewer lines.
  - `tail -f file` — follows a file live: as new lines are added (for example by a running application writing logs), you see them in real time. Useful for watching application logs while the app is running.
  - `grep` — find a specific word or pattern inside a file. Example: `grep extra dnf.log` highlights the lines containing "extra". `grep -i amazon file` makes the search case-insensitive, so it finds "Amazon" and "amazon" both.
- **Package management (Amazon Linux uses DNF):**
  - `dnf install <package>` — install a package.
  - `dnf remove <package>` — delete a package.
  - `dnf update` — update all current packages.
  - Every Linux distribution has a different package manager — DNF is Amazon Linux's.
- **sudo and root:**
  - Some commands need higher privileges. Running `dnf update` as a normal user gives an error: "This command has to be run with superuser privileges under the root user."
  - Fix it by putting `sudo` in front of the command — `sudo dnf update` — or switch to the root user completely with `sudo su`.
  - The **root user** is the first user in Linux and has the most privileges in the whole system. It can access every directory and run every command.
  - Best practice: do not work as root all the time. Run commands as your normal user (for example `ec2-user`), and add `sudo` only when a command needs it. Some folders (like the log folders) also need sudo just to enter them.
- **User management:**
  - `useradd` — add a new user.
  - `userdel` — delete a user.
- **File permissions:**
  - Linux controls which user can read, write and execute each file. `ls -la` shows the permissions of every file and folder.
  - The first character tells you the type: `d` means directory, `-` means file.
  - Then come three groups of three letters: **r** = read, **w** = write, **x** = execute. The three groups are for the **owner**, the **group**, and **others**.
  - Permissions also have numbers: read = 4, write = 2, execute = 1. Add them to make a combination — read + write = 6, read + write + execute = 7, read + execute = 5. So a permission like 764 means owner 7 (read+write+execute), group 6 (read+write), others 4 (read only).
  - Ownership can be changed too: a file owned by root can be given to `ec2-user` (with its group), using the change-owner command.
  - Note: the transcript cuts off near the end of this video, during the last permissions examples, so the final chmod/chown commands are not fully captured here. The number system above (4/2/1) is complete in the transcript.

**Important things to remember:**
- `whoami` = who you are logged in as. Connect from the console with the Connect button — no key needed.
- `mkdir`, `mkdir -p`, `ls`, `ls -la`, `touch`, `nano`, `cat`, `cp`, `mv`, `cd`, `rm`, `rm -r` — know what each one does.
- `cp` copies (original stays), `mv` moves or renames (original goes away). Both can rename a file.
- `rm -r` is recursive and deletes everything inside a folder — use it carefully.
- `less` = page by page (quit with `q`); `head -n 10` = first 10 lines; `tail -n 10` = last 10 lines; `tail -f` = live logs; `grep` = search for a word, `grep -i` = ignore case.
- Amazon Linux package manager = DNF: `dnf install`, `dnf remove`, `dnf update`.
- `sudo` = run one command with superuser privileges; `sudo su` = become root. Do not stay as root — use sudo only when needed.
- Permissions: r = 4, w = 2, x = 1. Three groups: owner, group, others. `d` = directory, `-` = file.

**Example:** `mkdir -p nest1/nest2/nest3` creates three nested folders in one command. `grep -i amazon dnf.log` finds every line with "Amazon" or "amazon" in the log file. `chmod 764 file.txt` would give the owner full rights (7), the group read+write (6) and others read only (4).

---

## 26. Connecting and Configuring EC2
**Duration:** 00:08:37 | **Video:** https://www.youtube.com/watch?v=RvfzIs8IXu4
**What this video is about:** Connecting to the EC2 instance created in the last video, installing the Nginx web server, replacing its default page with your own HTML page, and fixing the security group so the page is reachable in a browser.

**Key Points:**
- Go to the EC2 dashboard, open Instances, and select the instance. You can connect by SSH from the CLI, with PuTTY, or with the **Connect button** in the console — click Connect at the bottom and it takes 1–2 minutes to open an SSH session inside the browser.
- **Step 1 — update first:** run `sudo dnf update`. The instructor notes that most of the time the instance's libraries and applications are already updated, but it never hurts to double-check. Here it says all dependencies are resolved and there is nothing to do.
- **Step 2 — install Nginx:** install Nginx with `sudo dnf install nginx` and press `y` when it asks about the dependencies.
- **Step 3 — manage the service with systemctl:**
  - `systemctl status nginx` — check the service. Right after installing, it shows as loaded but inactive.
  - `systemctl start nginx` — start the service. Check the status again and it is now running.
  - `systemctl enable nginx` — this is the important one: it makes the service start automatically every time the system or instance restarts. If you do not enable a service, it will not start after a restart unless you start it manually.
- **Step 4 — find where Nginx keeps its web pages:** the files are in `/usr/share/nginx/html`. Inside it there is a default `index.html`.
- **Step 5 — replace the default page:**
  - First back up the default page: rename it with `mv` to `index.html.bak` (the instructor writes it as `index.bak`). Because this directory is owned by root, you need `sudo` in front of these commands.
  - Then create a new `index.html` with `touch`, and edit it with `sudo nano index.html`.
  - The instructor gets the HTML content from Amazon Q, Amazon's own AI assistant in the AWS Console, which you can also use as a basic chatbot to ask about AWS topics or problems.
  - Paste the HTML into the file, save with Ctrl+X, Y, Enter, and check it with `cat` — it shows "This is my basic HTML page" (the page says "Welcome to my website. This is my basic HTML page.").
- **Step 6 — restart the service:** restart Nginx with `systemctl restart nginx` so it serves the new page, and check the status again to confirm it is running.
- **Step 7 — open it in the browser:** your instance's public IP is accessed over **port 80 (HTTP), not port 443 (HTTPS)**. You cannot use HTTPS unless you have a domain.
- **Troubleshooting — "This site can't be reached":** the first try fails with this error. The fix is in the security group: go to the instance, open the Security tab, and check whether an inbound rule for port 80 exists. It does not, so open the security group, click Edit inbound rules → Add rule, choose HTTP (port 80 is filled in automatically), set the source to anywhere (`0.0.0.0/0`), and save. Wait a short time, refresh, and the page loads: "Welcome to my website. This is my basic HTML page."
- **Final check — restart test:** because the service was enabled, restarting the instance should bring the website back automatically. The instructor reboots the instance from the console. While it shuts down and restarts, refreshing the browser shows "This site can't be reached" again for a short time — that is expected — until the instance comes back up.

**Important things to remember:**
- Connect ways: CLI SSH, PuTTY, or the console Connect button.
- Always update first: `sudo dnf update`, then install with `sudo dnf install nginx`.
- `systemctl status / start / enable / restart` — and remember the difference: `start` runs the service now, `enable` makes it start on every reboot.
- Nginx web pages live in `/usr/share/nginx/html` — back up `index.html` before replacing it.
- Use `sudo` for commands in root-owned folders.
- A plain IP address is reached over HTTP (port 80), not HTTPS (port 443).
- Website not loading? First check the security group inbound rule for port 80.
- `systemctl enable` is what makes your website survive a reboot.

**Example:** After installing Nginx, the flow is: `systemctl start nginx` → `systemctl enable nginx` → replace `/usr/share/nginx/html/index.html` with your own page → `systemctl restart nginx` → add an inbound rule for HTTP (port 80, source `0.0.0.0/0`) → open `http://<your-public-ip>` in the browser.

---

## 27. Amazon Machine Images
**Duration:** 00:09:19 | **Video:** https://www.youtube.com/watch?v=2N2C2D9a_PA
**What this video is about:** What an Amazon Machine Image (AMI) is, the three types of AMIs, sharing and copying AMIs across accounts and regions, the Golden AMI idea, and how to create and launch from your own AMI.

**Key Points:**
- An **AMI (Amazon Machine Image)** is a ready-made template that already has applications, libraries and settings configured. You save a configured machine as an image and use it again and again.
- The instructor's example is a **stamp**: you make a stamp once, then you can use it on every document without making it again. An AMI works the same way — configure an EC2 instance once to fit your needs, save it as an image, and launch as many instances as you want from it.
- **Three types of AMIs:**
  1. **AWS-provided AMIs** — official images made and maintained by AWS itself, including Amazon Linux 2, Amazon Linux 2023 (the latest), Ubuntu, Windows Server and Red Hat. AWS handles all the testing and security for these.
  2. **Community / Marketplace AMIs** — images created by other administrators and engineers for their own needs and then published on the Marketplace. Some are free and some are paid. Example: an engineer who set up an Nginx instance can save it as an AMI and publish it, so another developer who does not know how to do that setup can launch an instance from it directly.
  3. **Custom AMIs** — images you create yourself from your own configured instance, for your own specific requirements, so you can reuse that exact setup whenever you want.
- **AMI sharing:** you can share an AMI with another AWS account by copying the AMI and giving that account's ID. Example: you configured an AMI with Nginx, and you share it with a developer friend's account so they can use it too.
- **Regional copying:** AMIs are region-specific. If you create an AMI in the Mumbai region, you cannot use it in the Europe region — you must copy it to the other region first, then use it there.
- **Use cases for sharing and copying:**
  - **Scaling / load balancing:** when production traffic grows and you need to scale from one instance to two or three, AWS uses the AMI through an Auto Scaling group to keep creating identical EC2 instances, all in the same state.
  - **Backup:** before making a major change to an instance, save it as an AMI so you have a backup to go back to.
- **Golden AMI strategy:** build one web server with all its configurations, security patches and settings done properly, and save it as an AMI. Then always launch from that same trusted AMI — whether you need to scale up, scale down, or recover from a problem — so you know every new instance will work.
- **Creating an AMI in practice (from the Nginx instance in the last video):** select the instance → Actions → Image and templates → Create image. Give it a descriptive name — the instructor names it after what it does (an Nginx website image). If the instance has more than one volume, choose which ones to include. Click Create image.
- Creating the image takes about 5–10 minutes or more, depending on the size of the volume — bigger volume, longer wait. The AMI first shows status **pending**; refresh the page to check, and when it changes to **available** you can use it.
- **Launching from your own AMI:** select the AMI → Launch instance from AMI. Instead of Quick Start, go to **My AMIs → Owned by me** and select your image (here the Nginx image). All the other launch steps are exactly the same as a normal launch.
- You can also find your AMI under EC2 → AMIs in the dashboard, and from there you can disable it or **deregister** it.
- **Region check:** the instructor is in EU North-1 (Stockholm), so the AMI can only be used in that region. To use it in Asia, for example, copy it first: choose the destination region (the example is Asia Pacific Singapore) and copy it there. Copying takes a few minutes.

**Important things to remember:**
- AMI = a reusable template (OS + applications + libraries + settings) — like a stamp, make it once, use it many times.
- Three types: AWS-provided (Amazon Linux 2/2023, Ubuntu, Windows Server, Red Hat), Community/Marketplace (free or paid, made by other engineers), Custom (your own).
- Create image: instance → Actions → Image and templates → Create image → descriptive name → wait for pending → available (about 5–10 minutes).
- Launch from it: My AMIs → Owned by me → Launch instance from AMI.
- AMIs are regional — copy an AMI to another region before using it there; share it with another account by giving the account ID.
- Golden AMI = one fully configured, patched and trusted image used for every launch, scaling and recovery.
- Use cases: scaling identical instances, backup before big changes.

**Example:** The Nginx instance from video 26 is saved as a custom AMI called "nginx" (descriptive name, since it hosts a website with Nginx). Any new instance launched from it already has Nginx installed and the website ready — no setup needed. To use it in Singapore, copy the AMI to the Asia Pacific (Singapore) region first.
---

## A note on the transcripts

These notes were written from the YouTube transcripts of each video. The transcripts are auto-generated and auto-dubbed (some in Urdu script), so a few small errors were fixed using standard AWS knowledge:

- Videos 1, 3, 4, 5, 7 and 8: the transcript cuts off mid-sentence near the end, so the notes cover everything up to the cut-off point.
- Video 2: the video says "five" NIST characteristics but lists six points — multi-tenancy is counted separately in the video, while in the standard NIST list it is part of resource pooling.
- Video 11, 12 and 13: Urdu-script transcripts, but clear and fully usable.
- Video 14: a stopped instance stops the compute charge — only storage and Elastic IP charges continue.
- Video 18: the Reserved 1-year price for m5.large is $496/year (not $4.96).
- Video 20: the transcript cuts off around 7:04, so the last troubleshooting point is incomplete.
- Video 21: a default public IP can change after stop/start; an Elastic IP is the static one that stays attached.
- Video 25: the transcript cuts off around 16:40, so the final chmod/chown examples are only partly covered.
- Market-share and region figures are kept as the instructor gave them in each video, so they can differ slightly between videos.
