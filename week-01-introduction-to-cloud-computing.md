# Week 1 — Introduction to Cloud Computing

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

**Total duration:** 03:58:38 | **Videos:** 27

This file covers the first week of the course in detail: what cloud computing is, the AWS platform, service and deployment models, the free tier and account setup, EC2, Linux basics, and Amazon Machine Images. Each video has its own section with the video link and duration, a clear definition, a full explanation, a real-life example, the key terms, and the points to remember for a test or interview. Comparison tables are included where they help, and the file ends with a Week 1 at a Glance table and a glossary of the week's terms.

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

---

# Week 1 — Introduction to Cloud Computing (Expanded, Videos 1–9)

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

This file is the expanded version of the first nine videos of Week 1. Each video has its own section with a definition, a detailed explanation, a real-life example, the key terms, and the points to remember for exams and interviews.

---

## 1. Introduction to Course and Instructor
**Duration:** 00:03:10 | **Video:** https://www.youtube.com/watch?v=LhSVlwtf5c0

### Definition

This is the opening video of the course. In about three minutes, the instructor welcomes you to DigiSkills Cloud Computing, explains in one line why cloud computing has changed the whole IT world, and introduces himself. It is a short video, but it sets the direction for the full course: you will learn cloud computing by doing practical work on AWS, not by memorizing theory.

### In Detail

**The old way of running a website or an application**

Not long ago, if a company wanted to run a website, store its data, or use an application, it had to buy its own big servers. A server is a powerful computer that stays on all the time and serves many users. Buying one was only the first cost. The company also had to hire employees just to look after those servers — people who could install them, fix them when they broke, and make sure they stayed online. A server that goes down means the website goes down, and a website that goes down means lost customers and lost money.

So the old way had two big problems. First, the upfront cost was very high: a good server could cost lakhs of rupees. Second, the running cost never stopped: salaries for the staff, electricity, internet, cooling, and a safe room to keep the machines in. And the worst part was the waste. A company might buy a server for lakhs of rupees, use it for one or two months, and then find it is no longer needed — but the money was already spent. You cannot return a server like a shirt you bought from a shop.

**The cloud way**

In the cloud computing era, all of that changes. You do not need to buy heavy servers yourself. You can rent a CPU or a full server easily, at any time, from a website. You use it for as long as you need it, and you pay only for what you used. If you need it for six hours, you pay for six hours. If you need it for a month, you pay for a month. When you do not need it anymore, you delete it and the billing stops. There is no big upfront payment, no room full of machines, and no team hired just to keep the hardware alive.

This is the basic idea the whole course is built on: computing power has become a rented service, like electricity. You do not build a power plant at home; you take electricity from the grid and pay the bill at the end of the month. In the same way, you do not buy a server; you rent computing power from a cloud provider and pay for what you use.

Think about what this means for a student. In the old way, learning about servers meant you needed a server — and a server cost lakhs of rupees, which no student can afford just for practice. In the cloud way, learning means opening an account, renting a small server for a few rupees per hour, and deleting it when the lesson is over. The cost of learning drops from lakhs to almost nothing. That is why this course can be practical: every student can get real hands-on experience on the same platform that runs Netflix and NASA, without buying any hardware.

The same change applies to businesses. A startup with a good idea no longer needs to raise lakhs of rupees for servers before it can even test whether the idea works. It rents a small server, tests the idea, and if the idea fails, it loses a few thousand rupees — not lakhs. If the idea succeeds, it rents bigger servers. The risk of starting a business has gone down, and the speed of starting has gone up. This is why cloud computing has become one of the most in-demand skills in the world, and why DigiSkills built a full course around it.

**What you will learn in this course**

The instructor explains that in this course you will learn how to create servers, how to use different types of storage for your data, and all the important cloud computing skills — each one with practical examples. The course is built around AWS (Amazon Web Services), the biggest cloud provider in the world, and the focus is on doing things yourself in the AWS console, not just reading about them.

**Who is teaching the course**

The instructor is Abdul Hadi. He has almost four years of experience in the cloud industry, working with different companies in different industries, so he has seen how cloud is used in real businesses, not only in textbooks.

His certifications show how broad his background is:

- **AWS Solutions Architect Associate** — the well-known AWS certification for designing systems on AWS.
- **Google Cloud Professional Cloud Architect** — the top-level architect certification from Google Cloud.
- **Certified Kubernetes Administrator (CKA)** — the certification for managing Kubernetes, the tool used to run containers at scale.
- **Oracle Cloud Infrastructure certifications (2–3)** — certifications from Oracle's cloud platform.

Apart from his cloud work, he is the founding Chief Technology Officer (CTO) of a US-based company, The Freelance PM Club. He is also an **AWS Community Builder** — an international AWS program that invites builders and community members from around the world. As a Community Builder, he gets the chance to speak at different places and talk with students about their problems and how to solve them. In simple words, he is not only a certified engineer; he is also someone AWS itself has recognized for helping the community learn.

That combination matters for a student. A teacher with only certificates can explain the theory, and a teacher with only job experience can tell stories — but a teacher with certificates across four cloud platforms, real industry experience, a CTO role, and a community role can do both: explain the idea properly and show how it is actually used in a real company. When he says a service is important, it is because he has used it in real work, not because he read about it in a book.

### Real-Life Example

Imagine a small shop owner in Faisalabad who wants to sell clothes online. In the old way, he would have to buy a server for 2–3 lakh rupees, hire someone to run it, and pay for electricity and internet every month — all before selling a single shirt. With the cloud, he rents a small server for a few thousand rupees a month, puts his shop online the same day, and if the shop does not work out, he deletes the server and stops paying. That is the change this course is about.

### Key Terms

- **Server** — A powerful computer that stays on all the time and provides a service, data, or resources to other computers over a network.
- **Upfront cost** — Money you pay in advance, before you start using something.
- **Pay-as-you-go** — You pay only for what you use, for the time you use it.
- **Cloud computing** — Renting computing services (servers, storage, and more) over the internet instead of buying and owning the hardware yourself.
- **AWS Community Builder** — An AWS program that recognizes people who build things on AWS and help others learn.
- **CTO (Chief Technology Officer)** — The senior person in a company who is responsible for all technology decisions.

### Remember / Exam Point

- Cloud computing means renting computing power instead of buying servers, and paying only for what you use.
- The old way: buy a server for lakhs of rupees + hire staff + pay for electricity, internet, and cooling. The cloud way: rent in minutes, pay per hour, delete when done.
- This course focuses on AWS and teaches servers, storage, and core cloud skills with practical examples.
- Instructor: Abdul Hadi — almost 4 years of cloud experience, AWS Solutions Architect Associate, Google Cloud Professional Cloud Architect, Certified Kubernetes Administrator, 2–3 Oracle Cloud certifications, founding CTO of The Freelance PM Club, and an AWS Community Builder.

---

## 2. Introduction to Cloud Computing Part I
**Duration:** 00:17:02 | **Video:** https://www.youtube.com/watch?v=J_zCzPG8bU4

### Definition

Cloud computing is the on-demand delivery of computing services over the internet with pay-as-you-go pricing. In simple words: instead of buying your own computers and servers, you rent computing power, storage, and software from a provider over the internet, and you pay only for what you use. This video explains the idea step by step — first what a server is, then why owning servers causes problems, then the definition, a short history, and finally the NIST characteristics of cloud computing.

### In Detail

**What is a server?**

A server is a powerful computer designed to provide services, data, or resources to other computers over a network. When you open daraz.pk, a server somewhere is sending you the pages, the product photos, and the prices. When a company runs its office software, a server is running it for all the employees at the same time.

A server has four main characteristics:

1. **Always on.** A server runs 24 hours a day, 7 days a week, 365 days a year. A computer that is switched off at night is not really a server, because nobody can reach it when it is off.
2. **Multi-user.** Many users can connect to one server at the same time. You, your friends, and your family can all use daraz.pk at once because a server is running behind it and serving all of you together.
3. **Reliable.** A server must not shut down or break easily. If the server running Daraz.pk goes down, the business loses money every minute and customers cannot buy anything.
4. **Networked.** A server is connected to other servers, through an internal network or the external internet. A server that is not connected to any network cannot serve anyone.

**The restaurant example**

The instructor explains a server with a restaurant example. A waiter in a restaurant shows you the menu, you place your order, and the food comes to you. A server works the same way. You open a website, click on a product, add it to your cart, and the server sends you the next page. And just like one waiter serves many tables in a restaurant, one server serves many people at the same time.

**Problems before cloud computing**

Before the cloud, if you wanted to host a website you had to buy a server, which costs around 2 to 5 lakh rupees. Then you had to hire someone who knew how to run it, find a room to keep it in, and arrange electricity and internet for it. Put all of this together — the room, the servers, the staff, the electricity, the internet, and the cooling — and you have what is called a **data center**. So even a small website needed a small data center behind it.

**The scaling problem**

Scaling means increasing or decreasing your resources according to demand. This is where owning servers hurts the most. During a Ramadan or Eid sale on Daraz, traffic jumps suddenly. Thousands of extra people open the website at the same time, and one server cannot handle so many users — it slows down or crashes. To fix it, you must buy another server, with more electricity, internet, and cooling costs. That takes days or weeks: ordering, delivery, installation, and setup.

Then the sale ends. Traffic drops back to normal, and you no longer need the second server — but you are still paying for it, because you already bought it. So manual scaling is slow, expensive, and hard. You buy too late, and you keep paying after the need is gone. This is the exact problem cloud computing was built to solve.

**The definition, broken into three ideas**

The video gives the standard definition: cloud computing is the **on-demand delivery of computing services over the internet with pay-as-you-go pricing**. There are three key ideas inside this definition:

1. **On-demand.** You get a server when you need it. You go to a website, pick the server you want, and add it. No shopping for hardware, no waiting for delivery.
2. **Internet access.** You can access cloud services from anywhere in the world, from a mobile, laptop, or PC. You only need an internet connection.
3. **Pay-as-you-go.** You pay only for what you use — nothing more.

**The electricity example**

The instructor explains pay-as-you-go with electricity. You do not build your own power plant at home. You take electricity from LESCO or WAPDA, use what you need, and get a bill at the end of the month for the units you used. Cloud works the same way. If one hour of a server costs 1,000 PKR and you use it for 6 hours, you pay only 6,000 PKR — instead of buying the whole server for 2 or 3 lakh rupees and trying to sell it later.

**A short history of cloud computing**

The idea of cloud computing is older than most people think. In the 1960s, computer scientists already thought that instead of every person buying a computer, there should be a place with many servers that could be rented out. But computers were not easily available then, so the idea waited.

In 2006, Amazon — an e-commerce store — had built a huge data center for its own needs and realized it had spare capacity. It started renting out parts of that data center. That became Amazon Web Services (AWS), the first big public cloud. Later, Google launched App Engine and Microsoft launched Azure, and the cloud industry grew from there.

**The NIST definition**

The video also gives the formal definition from NIST (the National Institute of Standards and Technology, USA): cloud computing is a model for enabling convenient, on-demand network access to a shared pool of configurable computing resources that can be rapidly provisioned and released with minimal management effort. In simple words: shared computing resources that you can get quickly, use, and release, with very little management work on your side.

**The NIST characteristics — five or six?**

The video says there are **five** NIST characteristics, but then it lists **six** points. This is worth noting, because it confuses students in exams. The standard NIST list actually has five characteristics, and the extra point in the video — multi-tenancy — is normally counted as part of resource pooling. Here are all six points the video lists:

1. **On-demand self-service.** If you need two servers, you can get two immediately from a website. You do not need to visit a shop or call a person.
2. **Broad network access.** You can access and manage your servers from anywhere, over the internet, from any device.
3. **Resource pooling.** The provider takes a big server and divides it into smaller parts for many users. For example, a server with 100 GB RAM can be split so that one person gets 5 GB, another gets 10 GB, and another gets 50 GB. This dividing is done through software called **virtualization**.
4. **Multi-tenancy.** Many customers share the same physical infrastructure but stay logically separate from each other. On GitHub, you and your friend both have accounts and upload your own code, but neither of you can see the other's private repositories without permission. Gmail works the same way — everyone has their own inbox, and nobody can read anyone else's emails. Same building, separate rooms, locked doors.
5. **Rapid elasticity.** You can quickly add servers when demand rises (like a Ramadan sale) and remove them when demand falls. Elasticity means the system stretches and shrinks with your need.
6. **Measured service.** You pay according to what you used. A server used for 6 hours is billed for 6 hours; a server used 24 hours a day for a month is billed for 30 days. Everything is measured, so the bill is fair.

For your exam, remember the standard NIST five: on-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service — and know that multi-tenancy is the idea of many customers sharing one physical system while staying separate, normally counted inside resource pooling.

### Real-Life Example

Daraz.pk during a Ramadan sale is the video's main example. Traffic spikes, one own server crashes, but on the cloud you add servers in minutes and remove them after the sale, paying only for the hours used. A student project works the same way: you need a server for your final-year project demo for two weeks, so you rent one for two weeks instead of buying a machine for 2 lakh rupees that will sit unused after the demo.

### Key Terms

- **Server** — A powerful computer that provides services or data to other computers over a network; always on, multi-user, reliable, networked.
- **Data center** — A facility with rooms full of servers, plus staff, electricity, internet, and cooling to keep them running.
- **Scaling** — Increasing or decreasing resources according to demand.
- **On-demand** — Getting a resource when you need it, without waiting.
- **Pay-as-you-go** — Paying only for what you use.
- **Virtualization** — Software that divides one big physical server into smaller virtual servers.
- **Resource pooling** — The provider's resources are pooled together and shared among many customers.
- **Multi-tenancy** — Many customers sharing the same physical infrastructure while staying logically separate.
- **Rapid elasticity** — The ability to add or remove resources quickly as demand changes.
- **Measured service** — Usage is measured and billed accordingly.
- **NIST** — National Institute of Standards and Technology (USA), which wrote the standard definition of cloud computing.

### Remember / Exam Point

- Server = powerful computer that provides services/data to other computers; always on (24x7x365), multi-user, reliable, networked.
- Old way: buy a server for 2–5 lakh rupees + hire staff + room + electricity + internet + cooling = a data center.
- Cloud computing = on-demand delivery of computing services over the internet with pay-as-you-go pricing. Three key ideas: on-demand, internet access, pay-as-you-go.
- Cloud history: idea in the 1960s, AWS launched in 2006, then Google App Engine and Microsoft Azure.
- NIST five characteristics (standard list): on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service. The video says "five" but lists six — the sixth, multi-tenancy, is part of resource pooling in the standard list.
- Scaling problem: manual scaling is slow and expensive; after a sale ends you keep paying for servers you no longer need.
- Electricity example: 1 hour = 1,000 PKR, so 6 hours = 6,000 PKR, instead of buying a server for 2–3 lakh rupees.

---

## 3. Introduction to Cloud Computing Part II
**Duration:** 00:09:29 | **Video:** https://www.youtube.com/watch?v=LRGFTaIXf_8

### Definition

This video answers the next question: if cloud computing is so good, what exactly do you gain from it — and when should you *not* use it? It covers the six benefits of cloud computing, compares on-premises with cloud side by side, explains the cases where owning your own servers is still the better choice, and introduces the "Big Three" cloud providers: AWS, Microsoft Azure, and Google Cloud Platform.

### In Detail

**The six benefits of cloud computing**

1. **Cost efficiency.** With your own server, you pay a large amount in advance — 2, 3, or 4 lakh rupees. On the cloud, you pay only for what you used: 6 hours, 10 hours, or 30 days, whatever it is. There is no big payment before you earn a single rupee from your project.
2. **Scalability.** You can create 3–4 servers in minutes when you need them (for example, during a sale) and delete them in minutes when you do not need them. In the old way, buying another server meant ordering, delivery, installation, and setup — days or weeks of waiting.
3. **Reliability.** Cloud gives you infrastructure that is always available. Your server is highly available across 3–4 locations, so if it goes down in one location, the same server can easily run in another location. Your users never see the failure.
4. **Agility.** Cloud has many services beyond just storage and servers. A web application developer does not need to install packages again and again — AWS has services that let you publish your project quickly. Agility means you move fast: you test an idea today instead of next month.
5. **Global reach.** AWS itself is in almost 33 regions (the figure given in this video), including the US, Europe, Asia, and Australia. You can choose any region according to your need — if your customer is in the US, deploy in the US; if your customer is in Asia, deploy in Asia. Your users get a fast response because the server is near them.
6. **Security.** With your own server, you need one person to manage it and sometimes a separate person for its security. On the cloud, the hardware security and much of the software security are managed by the cloud provider — cloud providers invest very heavily in security. This does not mean security is fully the provider's job: some security is still your own responsibility, and that is covered in detail later in the course in the Shared Responsibility Model.

**On-premises vs cloud**

"On-premises" means the servers are in your own building — you bought them, you own them, you look after them. Here is the comparison from the video:

| Point | On-premises (own servers) | Cloud |
|---|---|---|
| Upfront cost | You pay the full cost from your own pocket in advance | Minimal upfront cost; at the end of each month you pay only for what you used that month |
| Scale time | Buying another server, bringing it in, and maintaining it is a big headache | Create or delete 3–4 servers with a few clicks, in minutes |
| Maintenance | You may need to hire a professional to maintain the hardware | You do not maintain any hardware; you do not even know where your hardware is hosted |
| Global deploy | If your customer is in the US and you are freelancing from Pakistan, you cannot easily buy and host a server for them in the US | Provision a server in any region in the world |
| Security | You must manage all security best practices yourself | The provider manages all hardware-related security |
| Experimentation speed | To test a product you must buy a server first | Provision a server with a few clicks, test it, and delete it when done |

The last row matters a lot for students and freelancers. Developers and DevOps engineers often want to test things. On the cloud, testing costs almost nothing: you create a server, try your idea, and delete it. On-premises, every test starts with a purchase.

**When cloud is NOT the right choice**

This is one of the most important lessons in the video: cloud is not a 100% universal solution. Sometimes buying and managing your own server (on-premises) is easier and better. Three cases:

1. **Data and laws.** Many companies like banks and healthcare departments prefer to manage their own data and servers themselves. In the European Union, some laws force companies to manage their own servers, or to keep data inside their own country. If the law says your data cannot leave the country, the public cloud in another country is not an option.
2. **Workloads that run better on-premises.** Some companies have products that run more easily on their own servers than on the cloud — for example, old systems that were built for specific hardware, or work that needs extremely fast access to local machines.
3. **Hybrid cloud.** Often the answer is a mix. Out of 10 servers, 5 are on the cloud and 5 are on-premises (on servers you bought yourself). Many companies prefer to keep some servers on the cloud and some on-premises. Sensitive data stays at home; the public website runs on the cloud.

**Choosing cloud is a big decision**

Before recommending cloud to a customer or client, first listen to their requirements. Do they have security or legal issues? Are there country or state laws forcing them to manage their own data or servers? Do they have products that run better on their own servers? If the answer is yes, do not recommend cloud — run their services on-premises. It all depends on the requirements. A good cloud engineer does not push cloud on everyone; he asks first and recommends what fits.

**The "Big Three" cloud providers**

There are many cloud providers in the world, but this course covers one in detail — AWS. The three biggest are:

- **Amazon** (the e-commerce store) created **AWS — Amazon Web Services**.
- **Microsoft** (the company behind Windows) created **Microsoft Azure**.
- **Google** (the search engine company) created **GCP — Google Cloud Platform**.

Market share as given in the video: AWS 31–32%, Azure 23%, GCP 11%, and other clouds 34%. The numbers add up to about 100%.

Each provider has its strengths. **AWS** launched in 2006, has 31–32% market share, and offers more than 200 services. Its customers include Netflix, Airbnb, NASA, Samsung, and the US Department of Defense (DoD), plus millions of others. **Azure** integrates well with the Microsoft ecosystem — Microsoft Word, PowerPoint, and other Microsoft products — so companies that already use Microsoft tools often pick Azure. **GCP** is stronger for data analytics and AI/ML (artificial intelligence and machine learning) workloads, which is natural because Google itself runs on data and AI.

**Why learn AWS first?** AWS is the best place to start in cloud computing. It has the biggest market share, so there are many job opportunities. There are many certifications you can apply for after this course, and many different skills to learn. Once you understand cloud on AWS, learning a second provider like Azure or GCP becomes much easier, because the ideas are the same — only the names and buttons change.

### Real-Life Example

A freelancer in Faisalabad gets a client in the US who wants a website. In the old way, the freelancer cannot buy and host a server in the US from Pakistan. On the cloud, he opens the AWS console, picks the US region, creates a server in minutes, and the client's American customers get a fast website. And for a bank in Pakistan, the answer is different: the bank keeps its customers' account data on its own servers in its own building, because the law and the risk demand it, while its marketing website can still run on the public cloud. Same country, two different answers — because the requirements are different.

### Key Terms

- **On-premises (on-prem)** — Servers and infrastructure located in your own building, owned and managed by you.
- **Cost efficiency** — Getting the same work done while spending less money.
- **Scalability** — The ability to increase or decrease resources easily.
- **Reliability** — The system stays available and working, even when something fails.
- **Agility** — The ability to move fast, test ideas quickly, and publish without delay.
- **Global reach** — The ability to deploy your application in regions all over the world, near your users.
- **Hybrid cloud** — A mix of public cloud and on-premises (private) infrastructure.
- **Data sovereignty** — The idea that data must stay inside a particular country or region because of its laws.
- **Market share** — The percentage of the total market that one company holds.

### Remember / Exam Point

- Six benefits: cost efficiency, scalability, reliability, agility, global reach, security.
- On-premises = high upfront cost, slow scaling, you maintain the hardware, you manage all security. Cloud = minimal upfront cost, fast scaling, no hardware maintenance, provider manages hardware security.
- Cloud is NOT always right: banks, healthcare, and government often stay on-premises because of data laws (for example, EU laws) or because their workloads run better on their own servers.
- Hybrid cloud = some servers on the cloud, some on-premises.
- Big Three: AWS (Amazon), Azure (Microsoft), GCP (Google). Market share: AWS ~32%, Azure ~23%, GCP ~11%, others ~34%.
- AWS launched in 2006, 200+ services, customers include Netflix, Airbnb, NASA, Samsung, US DoD.
- Azure is strong on Microsoft integration; GCP is strong on data analytics and AI/ML.
- Before recommending cloud, always ask about the customer's requirements first — security, laws, and workload fit.

---

## 4. AWS Overview and Market Position
**Duration:** 00:05:37 | **Video:** https://www.youtube.com/watch?v=3WSs-6eaQIA

### Definition

AWS — Amazon Web Services — is the cloud computing platform built by Amazon. It launched in 2006 and is now the largest cloud provider in the world, with more than 200 services, about 31–32% of the global cloud market, and millions of customers including Netflix, Airbnb, NASA, Samsung, and the US Department of Defense. This video gives an overview of AWS: how it started, how big it is today, its main service categories, its market position, a first look at the AWS console, and the AWS certification path.

### In Detail

**How AWS started**

AWS launched in 2006. In that year it launched two major services that still matter today:

- **Amazon S3 (Simple Storage Service)** — a place to store files.
- **AWS EC2 (Elastic Compute Cloud)** — a server you rent from AWS.

For the first time in 2006, developers could launch a server with just a credit card or a debit card. Before that, launching a server meant buying hardware, finding a room, and hiring staff. After 2006, it meant opening a website and clicking a button. That change is the whole story of cloud computing in one sentence.

Amazon was able to do this because it had already built a huge data center for its own online store. It had more computing power than it needed for most of the year, so it started renting the spare capacity to others. What began as a side business became the biggest cloud platform on Earth.

**AWS by the numbers (at the time of recording)**

The video gives these figures, and the instructor himself notes that they change over time — he suggests Googling the current revenue numbers whenever you watch the video:

- **Revenue:** about $90 billion.
- **Market share:** 31–32% of the global cloud market.
- **Services:** more than 200.
- **Regions:** 39.
- **Availability Zones:** 105.
- **Customers:** millions, including Netflix, Airbnb, NASA, Samsung, and the US Department of Defense. (One part of the source notes "NSA" — the intended customer is the US defence and space sector: NASA and the US Department of Defense.)

Do not memorize these numbers as fixed facts. In an exam or interview, say "at the time of recording" and give the approximate figures. The point that matters is the scale: AWS is the biggest, the oldest, and the most widely used cloud in the world.

**The main AWS service categories**

AWS has more than 200 services, but they fall into a few big categories. The video introduces five of them, and each one will be discussed in detail in the upcoming sections:

| Category | What it is | Main services |
|---|---|---|
| Compute | Rented computing power — the servers and functions that run your code | EC2 (used as a server), Lambda (a serverless function) |
| Storage | Places to keep your files and data | S3 (Simple Storage Service) for storing files and videos, EBS (Elastic Block Store), which you attach to a server like a hard drive |
| Database | Managed databases, so you do not install or maintain database software yourself | RDS (Relational Database Service), which includes MySQL, PostgreSQL, and SQL Server; DynamoDB, a NoSQL database (similar in style to MongoDB) |
| Networking | The services that connect things together and deliver content to users | VPC (Virtual Private Cloud), Route 53 (a DNS service), CloudFront (a CDN — Content Delivery Network — that delivers your content fast to users everywhere) |
| Security and Monitoring | Services that protect your resources and watch how they are performing | Covered in detail later in the course |

Notice the pattern: for every job you used to do yourself on your own server — running code, storing files, running a database, setting up a network — AWS has a managed service for it. That is why the list is so long.

**Market position**

Market share as given in the video: AWS ~32%, Azure ~23%, Google Cloud ~11%, and other clouds ~34% (including IBM Cloud, Heroku, and DigitalOcean). These numbers change over time, but the order has stayed the same for years: AWS first, Azure second, GCP third.

**Why AWS is strong**

The video gives four reasons. First, AWS is the pioneer of cloud computing — it started in 2006, years before the others, so it has the best ecosystem and the biggest community. Second, there are many AWS communities in Pakistan too, locally, which you can join — you do not have to learn alone. Third, AWS has very good certifications, from Foundational to Associate to Professional and Specialty levels. Fourth, because AWS is the biggest, it has the most services, the most tutorials, and the most jobs.

**A first look at the AWS console**

The video shows the AWS console — the website where you manage all your AWS services. Three parts to notice:

- **Search bar at the top** — you can search for any service by name instead of hunting through menus.
- **Region selector on the right side** (highlighted with a green box in the video) — this shows which region you are working in, and it also shows service catalogs. Always check this before you create anything, because a service created in one region does not appear in another region.
- **Account and Billing in the top-right corner** — this is where your account ID, billing, and account information are shown.

**The AWS certification path**

After this course you can apply for AWS certifications. The path has four levels:

1. **Foundational** — for beginners. These are preferred if you are just starting. Check your knowledge first; free practice tests are available for every certification.
2. **Associate** — for people with 2–3 years of cloud computing experience. The best-known one is the AWS Solutions Architect Associate — the same certification the instructor holds.
3. **Professional** — the advanced level, much tougher than Associate.
4. **Specialty** — deep certifications in one area, such as security or networking. These are the toughest of all.

The practical advice from the video: do not jump straight to Professional. Start with Foundational, test yourself with the free practice tests, and move up step by step.

### Real-Life Example

A student in Faisalabad wants to learn cloud computing. In the old world he would need a server, a room, and money he does not have. With AWS, he creates a free tier account, launches an EC2 server in minutes, stores his project files in S3, and puts a database on RDS — all from his laptop at home, and mostly free while he is learning. The same platform that runs Netflix is available to a student for practice. That is the scale of AWS: it serves both the biggest companies in the world and a single student.

### Key Terms

- **AWS (Amazon Web Services)** — Amazon's cloud computing platform, launched in 2006, the largest cloud provider in the world.
- **EC2 (Elastic Compute Cloud)** — A virtual server you rent from AWS.
- **S3 (Simple Storage Service)** — AWS storage service for files, videos, and any data.
- **EBS (Elastic Block Store)** — Storage you attach to an EC2 server like a hard drive.
- **RDS (Relational Database Service)** — Managed relational databases (MySQL, PostgreSQL, SQL Server).
- **DynamoDB** — AWS NoSQL database, similar in style to MongoDB.
- **VPC (Virtual Private Cloud)** — Your own isolated network inside AWS.
- **Route 53** — The AWS DNS service, which turns domain names into IP addresses.
- **CloudFront** — AWS CDN that delivers content fast to users everywhere.
- **Lambda** — AWS serverless functions; you run code without managing a server.
- **AWS console** — The website where you create and manage AWS services.
- **Region** — A geographical location where AWS has data centers (covered in detail in Videos 8 and 9).

### Remember / Exam Point

- AWS launched in 2006 with S3 (storage) and EC2 (server). For the first time, a developer could launch a server with just a credit or debit card.
- AWS numbers at recording time: ~$90B revenue, 31–32% market share, 200+ services, 39 regions, 105 Availability Zones. These figures change — check current numbers before quoting them.
- Main categories: Compute (EC2, Lambda), Storage (S3, EBS), Database (RDS, DynamoDB), Networking (VPC, Route 53, CloudFront), Security and Monitoring.
- Market share: AWS ~32%, Azure ~23%, GCP ~11%, others ~34% (IBM Cloud, Heroku, DigitalOcean).
- AWS is strong because it is the pioneer, has the best ecosystem and biggest community, has local communities in Pakistan, and has a full certification path.
- Certification path: Foundational (beginners) → Associate (2–3 years experience) → Professional and Specialty (hardest). Free practice tests exist for every certification.
- The AWS console has a search bar on top, a Region selector on the right, and Account and Billing in the top-right corner.

---

## 5. Cloud Service Models Part I
**Duration:** 00:07:02 | **Video:** https://www.youtube.com/watch?v=V9m4_xkAfM0

### Definition

Cloud service models answer one question: **how much of the technology stack do you manage yourself, and how much does the provider manage for you?** There are three models: IaaS (Infrastructure as a Service), PaaS (Platform as a Service), and SaaS (Software as a Service). This video covers the first two — IaaS and PaaS. SaaS is covered in Part II (Video 6).

### In Detail

**The technology stack — the layers underneath every application**

Before you can understand the models, you need to understand the layers of a technology stack. Think of it as a building with floors, from bottom to top:

1. **Physical hardware** — the actual servers, disks, and network cables in the data center.
2. **Virtualization** — the software that divides one big physical server into smaller virtual servers.
3. **Operating system (OS)** — Linux or Windows, running on the virtual server.
4. **Runtime** — the environment that runs your code, like Python, Node.js, or Java.
5. **Middleware** — the software in the middle: web servers, databases, message queues, and other tools your application needs.
6. **Application** — your code: the website, the app, the software your users see.
7. **Data** — the information your application stores and uses.

Two rules never change, in any model. The provider **always** manages the bottom layers — physical hardware and virtualization. And the customer **always** manages the top layers — the application and the data. What changes between IaaS, PaaS, and SaaS is who manages the middle: the OS, the runtime, and the middleware.

**Virtualization, in simple words**

Virtualization means dividing one big server into smaller servers. The provider owns a huge physical machine with, say, 100 GB of RAM and many CPUs. Virtualization software cuts it into smaller pieces — one customer gets a virtual server with 5 GB RAM, another gets 10 GB, another gets 50 GB. Each customer sees only their own virtual server and cannot see the others. The provider does all of this for you, in every service model.

**IaaS — Infrastructure as a Service**

In IaaS, the provider manages the physical infrastructure and virtualization. The customer manages everything above that: the OS, the runtime, the middleware, the data, and the application.

The main reason to use IaaS is **maximum control**. You choose the operating system, you install whatever software you want, you configure everything exactly the way you need it. Nobody stops you — but nobody helps you either.

The AWS example is the **EC2 instance (Elastic Compute Cloud)**. The provider gives you the instance through physical hardware, virtualization, and networking. When you create an EC2 instance, its security configuration, backups, OS, runtime, applications, and data are your responsibility. Keeping it secure and highly available is your job — or your client's job, if you are working for a client.

IaaS is the right choice when you need something special. For example, if your application needs a library or a tool that a ready-made platform does not support, you use IaaS, because on EC2 you can install anything.

**PaaS — Platform as a Service**

In PaaS, the provider manages the infrastructure **and** the platform layer. The customer manages only the application and the data. The platform layer includes the OS, the runtime, and the middleware — in IaaS these were the customer's responsibility, but in PaaS they become the provider's responsibility (AWS, Azure, or GCP).

The main focus of PaaS is **developer focus**. If you are a developer with no infrastructure engineer and not much infrastructure knowledge, PaaS is for you. You write code; the provider handles the rest.

The AWS example is **AWS Elastic Beanstalk**. You manage only the application and data; the provider manages the middleware, runtime, OS, and infrastructure. You deploy your code — a website or backend code in Python, JavaScript, Java, or any supported language — and within a few seconds your application is live. You do not worry about which infrastructure or server to use or how to do the networking; AWS manages all of that.

PaaS is mainly used by developers and startups, and it gives you **faster time to market** — your product reaches users sooner, because you spend your time writing code instead of setting up servers.

**IaaS vs PaaS comparison**

| Point | IaaS | PaaS |
|---|---|---|
| Control | Highest control — you manage everything above the hardware | Medium control — sometimes you have the languages you need, sometimes you do not |
| Operating system | You manage the OS yourself | You do not need to manage the OS |
| Applications | Customer manages the applications | Customer manages the applications |
| Speed to deploy | A bit difficult and slow if you do not know infrastructure well | Much faster — infrastructure and networking are already provided and assembled |
| Expertise needed | A lot of skills — networking, Linux, Windows, and other high-level knowledge | You only need to know how to write and deploy your code |
| Main benefit | Maximum control | Developer focus and fast deployment |
| AWS example | EC2 | Elastic Beanstalk |
| Best for | Teams that need full control or custom setups | Developers and startups that want to ship fast |

The trade is simple: IaaS gives you control and asks for skill in return. PaaS takes the hard work away and asks you to accept its limits in return — if the platform does not support the language or library you need, you cannot use it, and you go back to IaaS.

### Real-Life Example

A developer in Faisalabad builds a website for a small shop in Python. With IaaS, she rents an EC2 server, installs Linux herself, installs Python, sets up the web server, configures the security, and then deploys her code — full control, but a full day of setup. With PaaS, she uploads the same Python code to Elastic Beanstalk and the website is live in seconds — AWS picked the server, installed the OS and Python, and did the networking. Same website, same code, very different amounts of work. The choice depends on whether she needs control or speed.

### Key Terms

- **IaaS (Infrastructure as a Service)** — The provider manages hardware and virtualization; the customer manages the OS, runtime, middleware, application, and data. Example: EC2.
- **PaaS (Platform as a Service)** — The provider manages hardware, virtualization, OS, runtime, and middleware; the customer manages only the application and data. Example: Elastic Beanstalk.
- **SaaS (Software as a Service)** — The provider manages everything; the customer only uses the software. Covered in Video 6.
- **Technology stack** — The layers of technology under an application: hardware, virtualization, OS, runtime, middleware, application, data.
- **Virtualization** — Dividing one big physical server into smaller virtual servers.
- **Runtime** — The environment that runs your code (Python, Node.js, Java, and others).
- **Middleware** — Software between the OS and the application, such as web servers and databases.
- **Elastic Beanstalk** — The AWS PaaS service: you upload code, AWS runs it.
- **Time to market** — How fast a product reaches its users.

### Remember / Exam Point

- Three service models: IaaS (Infrastructure as a Service), PaaS (Platform as a Service), SaaS (Software as a Service).
- Stack layers (bottom to top): physical hardware, virtualization, OS, runtime, middleware, application, data. Provider always manages hardware and virtualization; application and data are always the customer's.
- IaaS: provider manages hardware + virtualization; customer manages OS, runtime, middleware, app, data. Example: EC2. Main benefit: maximum control.
- PaaS: provider manages hardware, virtualization, OS, runtime, middleware; customer manages only app and data. Example: Elastic Beanstalk. Main benefit: developer focus and fast deployment.
- Virtualization = dividing one big physical server into smaller servers.
- IaaS needs networking, Linux, and Windows skills; PaaS needs only coding and deployment skills.
- If PaaS does not support the library or language you need, use IaaS.

---

## 6. Cloud Service Models Part II
**Duration:** 00:06:01 | **Video:** https://www.youtube.com/watch?v=ZtgXGbt2Vhg

### Definition

SaaS — Software as a Service — is the third cloud service model. In this model, the provider manages everything: the hardware, the platform, and the application itself. The customer only manages their own data and personalizes the software's settings. You do not install anything, you do not deploy anything, and you do not need any infrastructure knowledge. You just create an account, log in, and use the software. This video explains SaaS, then puts all three models together: the control-versus-convenience spectrum, how to choose between them, and AWS examples of each.

### In Detail

**SaaS — Software as a Service**

In SaaS, the provider manages the service for you, manages the application layer for you, and deploys the software for you. The customer only manages their own data and personalizes the software's settings. Nothing else is the customer's responsibility.

This is what you use when you need **maximum convenience**. You do not need to install the service, you do not need to deploy or manage the application, and you do not need any infrastructure knowledge at all.

You have almost certainly used SaaS already, even if you never heard the name. The examples from the video are:

- **Gmail** — email, ready to use in a browser.
- **Salesforce** — customer management software, used by companies.
- **Microsoft Office 365** — now a web app; Word, Excel, and PowerPoint in the browser.
- **Dropbox** — file storage and sharing.
- **Zoom** — video meetings.

If you have used any of these, you have already been using SaaS.

**Who uses SaaS?**

Almost everyone: single users, small to medium businesses, and sometimes large enterprises too — for example, Microsoft Office 365 is used by very large companies. SaaS is the most widely used of the three models, because most people do not want to build software; they want to use it.

**SaaS advantages and the trade-off**

The advantage is clear: no infrastructure responsibility at all. You just create an account, log in, and use the software in whatever way suits you.

The trade-off is also clear: there is almost no customization of the application itself. You cannot change the application's code. At most, you can change some settings — for example, some settings in Gmail, like your signature or your theme. If you need a feature Gmail does not have, you cannot add it yourself. You can only request it and wait. That is the price of convenience.

In the stack table, the provider manages everything; the customer manages only user settings and data input. The customer has the **least control** and the **highest convenience**. You do not need much technical expertise — you only need to know how to use the product.

**The full comparison: IaaS vs PaaS vs SaaS**

| Layer / point | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical hardware | Provider | Provider | Provider |
| Virtualization | Provider | Provider | Provider |
| Operating system | **Customer** | Provider | Provider |
| Runtime | **Customer** | Provider | Provider |
| Middleware | **Customer** | Provider | Provider |
| Application | **Customer** | **Customer** | Provider |
| Data | **Customer** | **Customer** | **Customer** |
| Control | Highest | Medium | Lowest |
| Convenience | Lowest | Medium | Highest |
| Expertise needed | High (networking, Linux, Windows) | Medium (coding, deployment) | Low (just use the product) |
| Speed to deploy | Slowest | Fast | Instant — just sign up |
| AWS examples | EC2, EBS, VPC | Elastic Beanstalk, Lambda | Amazon QuickSight, Amazon Connect |
| Everyday examples | Renting a server | Uploading code to a platform | Gmail, Dropbox, Zoom |

**The convenience-versus-control spectrum**

As you move from IaaS to PaaS to SaaS, control decreases and convenience increases. It is a straight trade:

- If you want maximum control and maximum responsibility, use **IaaS**.
- If you want a balance — you manage your code and the provider manages your infrastructure — use **PaaS**.
- If you want only convenience and do not want to manage anything — you just want to use a product or an app like Gmail — use **SaaS**.

There is no "best" model. There is only the model that fits the job.

**How to choose — the decision questions**

If a freelance client or a boss in a company asks you how to choose between the three models, ask a series of questions:

1. **How much technical expertise do you have?** If the team has strong technical expertise and wants full control and customization over their infrastructure, use IaaS.
2. **Do you only have developers?** If the client or company has only developers and wants to focus only on development, with no infrastructure skills or knowledge, PaaS is the best option for them.
3. **Do you just want to use a ready-made product?** If they just want to use an email service or any ready-made product — they do not want to build it or host it — SaaS is the best option.

**The practical rule**

The video gives a short rule you can use in real work:

- If you develop a website and you need customizations on the server, use **IaaS**.
- If it is a basic web app, you can use **PaaS**.
- If a web app like the one you need already exists and you can just use it, use that **SaaS** product.

Do not build what already exists. If Gmail already does what the client needs, do not build an email system on EC2.

**AWS examples of the three models**

- **IaaS:** EC2, EBS, VPC.
- **PaaS:** Elastic Beanstalk and Lambda. (Lambda is serverless — you run code without a server at all — and the video counts it as PaaS, because AWS manages the platform and you only provide the code.)
- **SaaS:** Amazon QuickSight (business dashboards and analytics) and Amazon Connect (a contact-centre service).

AWS provides all three models, and there are many other services that fit into these three models too. Once you learn to see every AWS service through this lens — "who manages what?" — the whole AWS catalog becomes easier to understand.

### Real-Life Example

A student needs three things for his final-year project. He needs email for his team — he uses Gmail (SaaS), because building an email system makes no sense. He needs to deploy a small web app his team wrote in Python — he uses Elastic Beanstalk (PaaS), because the team are developers, not server administrators. And he needs a custom server with a special library for image processing that Beanstalk does not support — he rents an EC2 instance (IaaS) and installs the library himself. One project, three models, each chosen for a different reason.

### Key Terms

- **SaaS (Software as a Service)** — The provider manages everything; the customer manages only data and settings. Examples: Gmail, Salesforce, Office 365, Dropbox, Zoom.
- **Control vs convenience spectrum** — As you move IaaS → PaaS → SaaS, control goes down and convenience goes up.
- **Customization** — Changing software to fit your own needs. SaaS allows almost no customization of the code.
- **Amazon QuickSight** — AWS SaaS service for business dashboards and analytics.
- **Amazon Connect** — AWS SaaS service for contact centres (customer support phone systems).
- **Lambda** — AWS serverless functions; you provide code, AWS runs it. The video lists it under PaaS.

### Remember / Exam Point

- SaaS: provider manages everything; customer manages only data and settings. Examples: Gmail, Salesforce, Office 365, Dropbox, Zoom.
- Control decreases and convenience increases as you move IaaS → PaaS → SaaS.
- One-word summary: IaaS = most control, PaaS = deployment speed, SaaS = simplicity and convenience.
- AWS examples: IaaS — EC2, EBS, VPC; PaaS — Elastic Beanstalk, Lambda; SaaS — QuickSight, Amazon Connect.
- Choosing rule: strong technical skills + full control needed → IaaS; only developers, no infrastructure skills → PaaS; just want to use a ready product → SaaS.
- Practical rule: need server customizations → IaaS; basic web app → PaaS; the app already exists → use the SaaS product.
- SaaS trade-off: almost no customization of the application code — only settings can be changed.

---

## 7. Cloud Deployment Models
**Duration:** 00:13:19 | **Video:** https://www.youtube.com/watch?v=iKIOWZ0qXek

### Definition

Cloud deployment models answer one question: **is the infrastructure shared with others, or do you own it by yourself?** Service models (Video 5 and 6) asked who manages the stack. Deployment models ask who owns and shares the infrastructure. There are five deployment models: public cloud, private cloud, hybrid cloud, multi-cloud, and community cloud. Each one is a different answer to the same question, and each one fits a different kind of organization.

### In Detail

**Public cloud**

In the public cloud, the infrastructure is owned by the provider (AWS, Azure, GCP) and shared by different organizations, accessed over the internet. The same physical hardware is shared by many different users — your virtual server may sit on the same physical machine as another company's virtual server, but virtualization keeps you completely separate from each other.

The main benefit is **cost sharing**. Buying your own server is very costly, but if you share a resource, you share its cost too. You also get **elasticity**: you can easily create and destroy resources as needed, in minutes.

Public cloud is best for startups with a good product idea that want to deploy quickly, for modern applications like Gmail, Salesforce, and Dropbox (which are all hosted on some public cloud), and for enterprise workloads with variable traffic — like an Eid or Ramadan sale where users are sometimes many and sometimes few.

The main limitation is exactly what makes it cheap: the infrastructure you use is physically shared with others. Some countries, states, or regions have data sovereignty laws you must follow. Sometimes the law says you cannot share a server with someone else, or your data must stay (reside) in your own country or region. Because of this, some companies like banks, healthcare organizations, and governments prefer not to go to the public cloud.

**Private cloud**

In a private cloud, you buy all the servers and networking yourself, hire a workforce to maintain them, and build a small data center. It is your cloud, for your organization only — nobody else uses it.

The benefits are clear. You have full control over all your servers. The hardware is physically in your preferred location. And it follows your compliance requirements, because you decide everything: where the data sits, who can touch the machines, and which rules are followed.

The trade-offs are equally clear. You spend a large amount of capital (upfront money) to buy servers, maintenance, switches, and networks. Scaling is difficult — when you sometimes have more customers and sometimes fewer, scaling a physical server is hard, because you cannot create a physical machine with a click. And there is operational complexity: you must hire a workforce to maintain those servers and switches, day and night.

A private cloud is not the same as "no cloud". You still use cloud ideas — virtualization, self-service, pay-per-use inside your own company — but the infrastructure is yours alone.

**Hybrid cloud**

A hybrid cloud is public cloud + private cloud, connected so that data and applications can move between them. You keep the sensitive work at home and put the rest on the public cloud.

How are they connected? Two major options:

- **VPN** — your traffic goes encrypted over the internet. It is cheaper and faster to set up.
- **Dedicated connection** — you connect the public cloud to your private cloud directly through a physical line, so your data does not travel over the public internet at all. (On AWS this is called Direct Connect.)

Which one you choose depends on your requirements. Some laws or compliance rules require a VPN; others require a separate dedicated connection so the data never touches the internet.

The video's example is a bank. The bank keeps its sensitive financial data in a private cloud on physical hardware that is not shared with anyone. Less sensitive applications, like marketing or HR department apps, are hosted on the public cloud because they are easy to host there. One organization, two clouds, each doing the job it is best at.

**Multi-cloud**

Multi-cloud means using more than one cloud provider — for example, AWS together with Azure, or Azure with GCP, or GCP with AWS.

Organizations do this for three reasons:

1. **Vendor lock-in.** If you depend on one vendor for a specific service, or their regions go down temporarily, you are stuck. So organizations host part of their data on one cloud provider and part on another. If one provider has a problem, the other keeps working.
2. **Best-of-breed.** Sometimes AWS has very good compute services, but Azure has very good integration with Office products like Microsoft Word and Excel. So you use Azure for those integrations and AWS for your compute — the best service from each provider.
3. **Redundancy.** Spreading across providers also gives you a backup if one provider fails.

The difficulties are real. You need professionals who know AWS **and** professionals who know Azure — finding that combined skill set is quite difficult. Management and security also get harder, because you must manage and secure each cloud provider separately: two consoles, two billing systems, two sets of security rules.

Note the difference from hybrid cloud: hybrid is public + private (your own data center). Multi-cloud is two or more public clouds. A company can be both hybrid and multi-cloud at the same time.

**Community cloud**

A community cloud is shared infrastructure for a specific industry or a group with common requirements. Several organizations with the same rules share one cloud that is built for them.

The video's example is government institutions. Government data is highly sensitive and must be protected as much as possible. So providers like AWS and Azure build separate regions only for government institutions, so that compute and resources are provided only to government institutions. That specific region or data center cannot be sold to anyone else. This is also called a **government cloud**. (On AWS, this is the GovCloud region.)

Cost is shared, like in a public cloud, because several organizations split it. Control is moderate, because organizations must follow the specific laws of that industry or group — you get more control than a public cloud, but less than your own private cloud. Community cloud is best for governments, healthcare, and financial institutions — groups that share strict rules and high sensitivity.

**The full comparison**

| Point | Public | Private | Hybrid | Multi-cloud | Community |
|---|---|---|---|---|---|
| Who owns it | Provider (AWS, Azure, GCP) | One organization | Both: provider + the organization | Two or more providers | Several organizations of one group |
| Who can access it | Anyone can access it | Only one organization | The organization, across both sides | The organization, across providers | Only members of that group/industry |
| Cost | Lowest (pay-as-you-go) | Highest (big upfront capital) | Mixed | Depends on which provider runs which workload | Shared, like a public cloud |
| Control | Low | Very high | Balanced: full control of the private side, limited control of the public side | Gets a bit complex, because security must be managed on each provider separately | Moderate, because of industry laws |
| Best for | Startups, modern apps, variable workloads | Compliance, full control, sensitive data | Enterprises and financial institutions that need high speed and heavy workloads | Avoiding vendor lock-in, using the best service from each provider | Government, healthcare, financial institutions |

**How to choose — ask three questions**

The video gives three questions to ask before recommending any deployment model:

1. **What are your compliance and regulatory requirements?** Are you in a region or country with specific compliance rules? The three major ones in the industry are **GDPR** (for the European Union — the law that protects people's personal data), **HIPAA** (for US healthcare — the law that protects patients' medical data), and **PCI DSS** (for the banking sector — the standard for handling card payments safely).
2. **What is your budget and team capacity?** Can they even afford a private cloud? This gives a big clue whether they should buy a private cloud or go to a public cloud. A startup with three people cannot run a data center.
3. **Do you have any existing on-premises infrastructure?** Many companies still have on-premises infrastructure and cannot shift 100% of their workloads to the public cloud. So you either modernize their infrastructure into a private cloud, or you create a hybrid cloud where some workloads stay on-premises.

A good answer to "which deployment model?" always starts with these questions. The model follows the requirements — not the other way around.

### Real-Life Example

A bank in Pakistan keeps its customers' account balances and transaction records in a private cloud inside its own building — the law and the risk demand hardware nobody else shares. Its marketing website and its HR portal run on the public cloud, because they are not sensitive and they need to scale when a new campaign brings a rush of visitors. And a group of government departments shares a government cloud region that no private company can buy into. Three deployment models, one country, each chosen because the requirements demanded it.

### Key Terms

- **Public cloud** — Provider-owned infrastructure, shared by many organizations, accessed over the internet.
- **Private cloud** — Infrastructure owned and used by a single organization only.
- **Hybrid cloud** — Public cloud + private cloud, connected so data and applications move between them.
- **Multi-cloud** — Using more than one public cloud provider.
- **Community cloud** — Infrastructure shared by several organizations of the same industry or group with the same requirements. Also called a government cloud when it serves government.
- **Vendor lock-in** — Being stuck with one provider because moving away is too hard or too expensive.
- **Best-of-breed** — Picking the best service from each provider instead of taking everything from one.
- **Data sovereignty** — Laws that say data must stay in a particular country or region.
- **VPN (Virtual Private Network)** — An encrypted connection over the internet.
- **Dedicated connection** — A private physical line between your data center and the cloud (AWS Direct Connect).
- **GDPR** — The EU law that protects people's personal data.
- **HIPAA** — The US law that protects patients' medical data.
- **PCI DSS** — The security standard for handling card payments.

### Remember / Exam Point

- Five deployment models: public, private, hybrid, multi-cloud, community.
- Public = provider-owned, shared, cheapest, least control; best for startups and variable workloads; limited by data sovereignty laws.
- Private = own data center, full control, high capital cost, hard to scale, needs a workforce to maintain it.
- Hybrid = public + private connected by VPN or dedicated connection; sensitive data stays private, other apps go public.
- Multi-cloud = more than one public provider; avoids vendor lock-in and uses the best service from each, but needs skills for each provider and separate security.
- Community = shared by one industry/group (example: government cloud); shared cost, moderate control.
- Choosing questions: compliance (GDPR, HIPAA, PCI DSS), budget and team capacity, existing on-premises infrastructure.
- Hybrid is public + private. Multi-cloud is two or more public clouds. A company can be both.

---

## 8. AWS Global Infrastructure Part I
**Duration:** 00:09:28 | **Video:** https://www.youtube.com/watch?v=3JIwK4N0V8c

### Definition

AWS global infrastructure is the physical foundation of the whole cloud: the data centers spread around the world, and how they are organized. There are three levels in the hierarchy: **Region → Availability Zone → data center**. Everything you build on AWS sits inside this hierarchy. This video explains Regions and Availability Zones: what they are, how to read their codes, and the four factors for choosing a Region.

### In Detail

**The three levels**

1. **Region** — a geographical location anywhere around the world, containing a full cluster of AWS data centers.
2. **Availability Zone (AZ)** — a physically separate data center building (or group of buildings) inside a Region.
3. **Data center** — the actual facility where your servers, storage, and related networking equipment are installed.

In short: a Region contains several Availability Zones, and each Availability Zone is a data center (or a group of them). When you create something on AWS, you always create it inside a Region, and usually inside one or more Availability Zones of that Region.

**What is an AWS Region?**

A Region is a distinct geographical location containing a full cluster of AWS data centers. At the time of recording, there are around **39 live AWS Regions** — in the US, Europe, Asia, South Asia, and other locations. AWS Regions cover North America, South America, Europe, the Middle East, Africa, and Asia Pacific.

Each Region operates independently. If one whole Region fails, another Region is completely separate from it — one Region going down has no effect on another Region. That independence is the whole point: a disaster in one part of the world should not take down the other part.

**How to read Region codes**

In the AWS console you do not see Region names; you see Region codes. The code has three parts: a geographical area, a direction, and a number. Examples from the video:

| Code | How to read it | Location |
|---|---|---|
| us-east-1 | US = United States, East = the location, 1 = the number | North Virginia, USA |
| us-west-2 | United States, West, number 2 | Oregon, USA |
| ap-south-1 | AP = Asia Pacific, South = the location, 1 = the number | Mumbai, India |
| me-south-1 | ME = Middle East, South, 1 | Bahrain |
| eu-west-1 | EU = Europe, West, 1 | Ireland |

There are more than 39 different Regions, and you can see each Region's code when you create your AWS account. Once you understand the pattern, you can read any code: the letters tell you the part of the world, the direction tells you where inside it, and the number tells you which one it is.

**Important warning: check your Region**

Always check which Region you have selected. If you create a service in ap-south-1 (Mumbai) and then change your Region to Ireland or somewhere else in Europe, that service will not show up — the service stays in the Region where it was created. It is not lost; it is simply in the other Region. Beginners lose hours to this mistake: they create a server, switch regions, and think the server has disappeared. It has not. Change the Region back and it is there.

**Four factors for choosing a Region**

1. **Latency and proximity.** Choose the Region where most of your customers are, so the server is closest to them and the response time is the best. Latency means the delay in response — lower latency is better. A user in Lahore gets a faster response from Mumbai (ap-south-1) than from Virginia (us-east-1), because Mumbai is much closer.
2. **Data residency and compliance.** Every country, state, and region has different laws and compliance rules. If a law says your data must stay in your own country, choose a Region in that country. If a European law says the data must stay in Europe, pick a European Region.
3. **Service availability.** Not every service is available in every Region. When AWS launches a new service, it first puts it in one or two Regions; if the response is good, it then makes it available in all other Regions. So before using a service, check whether it is available in your selected Region — otherwise you will search for it and not find it.
4. **Pricing.** Prices vary between Regions. Typically us-east-1, the oldest AWS Region, is the lowest in cost. Pricing depends on the Region you choose, so the same server can cost a different amount in Mumbai and in Virginia.

**What is an Availability Zone?**

An Availability Zone is one or more physically separate data center buildings within a Region. Each AZ is a name for a physical data center, and a Region has more than one AZ. One AZ can be in one city and another AZ in a different city — they can be in the same city or different cities, but they are physically separate from each other.

Each AZ has its own independent power supply, backup generators, cooling, and physical security. AZs are connected through AWS's own private, dedicated, low-latency infrastructure — a fast private network that only AWS uses.

Every Region has at least three Availability Zones, so you can make your application highly available. Three is the minimum that makes real redundancy possible: if one fails, two are left.

**AZ naming — the Mumbai example**

The Mumbai Region (ap-south-1) is used a lot in Pakistan because of low latency. ap-south-1 has at least three AZs. You take the Region code and add a, b, and c to it: **ap-south-1a, ap-south-1b, ap-south-1c**. "a" means building A in one city, "b" means building B in another city, and "c" means building C in a third city. The important point is that the network latency between them is very low — the connection is very fast — and they have independent power supplies and backups, so if one AZ goes down, the other AZs are still available.

One detail worth knowing: the letters a, b, and c do not mean the same physical building for every customer. AWS maps them differently per account, so your ap-south-1a may not be my ap-south-1a. The letters are labels, not fixed addresses. What matters is that they are separate.

**Single AZ vs multi-AZ — high availability**

When you use the public cloud, always deploy your application in multiple Availability Zones. The video's example makes the reason obvious. If you deploy your application in a single AZ and a natural disaster like a flood or a hurricane shuts down that data center, your application was hosted in only that one data center, so your application goes 100% down. Everything stops.

To avoid this, use **high availability**: deploy the same application in more than one Availability Zone — the video recommends three. If one AZ goes down — for example, ap-south-1b — your application is still running in ap-south-1a and ap-south-1c. One failure means no impact. And with three AZs, even if two go down, you still have at least one left.

This is the most practical lesson of the video: a single AZ is a single point of failure. Multi-AZ is the default for anything serious.

### Real-Life Example

A student in Lahore builds a website for a small shop in Faisalabad. He picks ap-south-1 (Mumbai) because it is the closest Region, so his customers get the fastest response. He deploys his application in ap-south-1a, ap-south-1b, and ap-south-1c. One day a flood shuts down the data center in ap-south-1b. His shop stays online, because the same application is still running in the other two zones and his customers never notice. If he had used only one zone, the shop would have been down all day — and a shop that is down sells nothing.

### Key Terms

- **Region** — A geographical location containing a full cluster of AWS data centers. About 39 Regions at the time of recording.
- **Availability Zone (AZ)** — A physically separate data center building (or group of buildings) inside a Region. Each Region has at least 3 AZs.
- **Data center** — The facility where servers, storage, and networking equipment are installed.
- **Region code** — The short name for a Region, such as us-east-1, ap-south-1, eu-west-1.
- **Latency** — The delay in response. Lower latency is better.
- **Data residency** — The rule that data must stay in a particular country or region.
- **High availability** — Designing a system so it keeps working even when one part fails.
- **Single point of failure** — One part whose failure stops the whole system.
- **Multi-AZ** — Deploying an application in more than one Availability Zone.

### Remember / Exam Point

- Hierarchy: Region → Availability Zone → data center. Everything you build on AWS sits inside this hierarchy.
- Region = a distinct geographical location with a full cluster of AWS data centers. ~39 Regions at the time of recording; each Region operates independently.
- AZ = one or more physically separate data center buildings inside a Region. Each Region has at least 3 AZs. Each AZ has its own power, backup generators, cooling, and security.
- Region codes: us-east-1 (N. Virginia), us-west-2, ap-south-1 (Mumbai), me-south-1 (Middle East), eu-west-1 (Europe). Mumbai (ap-south-1) is the closest Region for users in Pakistan.
- AZ codes: Region code + a/b/c — for example, ap-south-1a, ap-south-1b, ap-south-1c.
- A service created in one Region does not appear in another Region — always check your selected Region.
- Four factors for choosing a Region: latency and proximity, data residency and compliance, service availability, pricing (us-east-1 is usually cheapest).
- Always deploy in multiple AZs for high availability — one AZ failure should mean no impact. The video recommends three AZs.

---

## 9. AWS Global Infrastructure Part II
**Duration:** 00:07:54 | **Video:** https://www.youtube.com/watch?v=okkd_JNN500

### Definition

Regions and Availability Zones are the two big parts of AWS global infrastructure. Along with them, there are two smaller parts: **Edge Locations** and **Local Zones**. Edge Locations are small facilities near major cities that cache content so users get it fast. Local Zones are like small Availability Zones placed near big cities, giving real compute services with ultra-low latency. This video explains both, what caching is, how CloudFront uses Edge Locations, and when each one is the right choice.

### In Detail

**Edge Locations**

An Edge Location is a small AWS facility — a small AWS data center — built around major cities. As of 2026, there are more than **600 Edge Locations in 90+ cities in 47+ countries**.

An Edge Location is not a full Region and not a full Availability Zone. Like an AZ, it is a data center, but inside it you only have **caching** options — not the full compute, storage, and networking services of an AZ. You cannot run a server there. You can only store copies of content there so that users nearby get it quickly.

**What is caching?**

Caching means bringing faraway data closer to you. If you have data that you are accessing from a faraway server, caching means storing a copy of that data at a place near you, so the next time you ask for it, it comes from nearby instead of from far away. The first request is slow; every request after that is fast.

**How Edge Locations work — with and without CloudFront**

Suppose a server is hosted in Virginia, USA, and you are a user in Karachi or Lahore. If you access that website without CloudFront, the data comes from far away every single time, so it takes a long time to load.

With CloudFront, the customer's origin server is still in Virginia, USA, and you are still in Karachi or Lahore. The first time, you feel a little slowness while the data is fetched from the origin server and delivered to you. But AWS also stores that data at the Edge Location nearest to you. The next time you fetch the same data, it comes from your nearest Edge Location, not from the USA — and you get a much faster response.

That is the whole trick: the first user pays the cost of the long trip; every user after that gets the short trip.

**CloudFront — the CDN**

CloudFront is a CDN (Content Delivery Network) that combines all these Edge Locations into one network and delivers cached data to you. It is the service that sits in front of your website and decides: is this content already cached at a nearby Edge Location? If yes, serve it from there. If no, fetch it from the origin server, serve it, and store a copy for next time.

Edge Locations are also used by Route 53 (the AWS DNS service) and AWS Global Accelerator, but content delivery with CloudFront is their main purpose.

**The Netflix example**

Netflix has very long videos, seasons, and movies. How does it give you such a fast response? With the same Edge Locations. Many users fetch the same data from the origin server. The first time, a user gets a slow response, but the data is stored in an Edge Location for the next time. The next day, if you and I fetch the same data again, it is provided from our nearest Edge Location.

The video gives a general rule: when you load a website whose company is headquartered in the US and you still get a fast response, CloudFront is likely involved. As a freelancer, if a client's website is slow for international users, the big recommendation is to use CloudFront and its Edge Locations.

**CloudFront also protects you from DDoS attacks**

CloudFront protects you from DDoS attacks — Distributed Denial of Service attacks — by default. In a DDoS attack, a very high volume of traffic is sent to your website to make it slow or to take it down completely. Because CloudFront sits in front of your website and spreads the traffic across hundreds of Edge Locations, it absorbs the attack before it reaches your server. This protection comes with CloudFront by default; you do not have to set it up separately.

**Local Zones**

Local Zones are more like Availability Zones and quite different from Edge Locations. Like an AZ, a Local Zone provides storage, networking, and compute services — real servers, not just cached copies. The difference is that a Local Zone is a data center closer to big cities.

They are currently used a lot in major US cities like Los Angeles, Chicago, Dallas, and Boston. They run real AWS compute services, just like Availability Zones, and their main purpose is **fast response (ultra-low latency)**.

Local Zones are used when even the nearest Region is too far. Three use cases from the video:

1. **Gaming.** If your Availability Zone or server is very far from you, you feel a delay or lag in gaming. To reduce that lag, you fetch the server that is physically closest to you. A Local Zone provides that, giving you single-digit latency — a delay of less than 10 milliseconds, so small you cannot feel it.
2. **Live video production.** If you are doing live video production and the audio and video are joined together, but the video arrives a little later or earlier than the audio, the whole video becomes useless because the audio and video are not properly in sync. Local Zones help avoid that delay.
3. **Financial institutions.** Banks and trading platforms need very fast speed — sub-millisecond latency, meaning latency even less than a millisecond. A trade that arrives a millisecond late can lose money. AWS introduced Local Zones to provide that fast connectivity to the physically nearest Availability Zone or Local Zone.

In short: if your application needs the server to be almost next door, and a Region is too far away, a Local Zone is the answer.

**The full comparison — all four parts of AWS global infrastructure**

| Point | Region | Availability Zone (AZ) | Edge Location | Local Zone |
|---|---|---|---|---|
| Size | The biggest part — a full cluster of data centers | One or more data center buildings inside a Region | A small facility near a major city | A small data center near a big city |
| What it provides | All AWS services; your applications live here | Full compute, storage, and networking | Caching only — no servers to run | Full compute, storage, and networking |
| How many | ~39 Regions (at the time of recording) | At least 3 per Region (105 total at the time of recording) | 600+ in 90+ cities, 47+ countries (as of 2026) | In major US cities like Los Angeles, Chicago, Dallas, Boston |
| Main purpose | Geographically independent home for your applications | Fault tolerance and high availability | Delivering cached content fast (CloudFront) | Ultra-low latency near big cities |
| Used for | Running your whole application | Keeping it running when one data center fails | Fast websites and video (Netflix, CloudFront) | Gaming, live video production, financial trading |
| Example | ap-south-1 (Mumbai) | ap-south-1a, ap-south-1b, ap-south-1c | Nearest Edge Location to Karachi or Lahore | A Local Zone in Los Angeles |

Note: the video also implies a fifth idea in the same family — **Wavelength Zones**, which are like Local Zones but built inside telecom (5G) networks for mobile applications that need ultra-low latency. The video itself does not cover Wavelength Zones; they are mentioned here only so you recognize the name if you meet it in AWS documentation. The pattern is the same: bring the compute closer to the user.

**The full hierarchy**

Putting Videos 8 and 9 together, the hierarchy is: **Region → Availability Zone → data center**, with **Edge Locations** and **Local Zones** as smaller extensions that sit closer to users. Regions are biggest, AZs give high availability, Edge Locations cache content, and Local Zones give ultra-low latency near cities.

### Real-Life Example

A shop in Faisalabad runs a website hosted on a server in Virginia, USA. A customer in Lahore opens the website for the first time and it loads slowly — the data travelled across the world. But CloudFront cached the page at the Edge Location nearest to Lahore, so the second customer opens the same page and it loads in a second. The shop owner never moved his server; the cloud moved a copy of his website closer to his customers. And if that same shop owner ran a live video sale where the audio and video had to stay perfectly in sync, he would want his server in the nearest possible place — that is the job a Local Zone does.

### Key Terms

- **Edge Location** — A small AWS facility near major cities, used only for caching. 600+ Edge Locations, 90+ cities, 47+ countries (as of 2026).
- **Caching** — Storing a copy of faraway data near the user so the next request is fast.
- **CloudFront** — The AWS CDN that uses Edge Locations to deliver cached content; also used by Route 53 and Global Accelerator; protects against DDoS attacks by default.
- **CDN (Content Delivery Network)** — A network of servers that delivers cached content to users from the nearest location.
- **Origin server** — The main server where the original content lives (for example, the server in Virginia).
- **Local Zone** — A data center near a big city that provides full compute, storage, and networking with ultra-low latency.
- **DDoS attack (Distributed Denial of Service)** — An attack that floods a website with a very high volume of traffic to slow it down or take it down.
- **Latency** — The delay in response. Single-digit latency means less than 10 milliseconds; sub-millisecond means less than one millisecond.
- **Global Accelerator** — An AWS service that routes users to the best endpoint using Edge Locations.

### Remember / Exam Point

- Edge Location = a small AWS data center near major cities, used only for caching. 600+ Edge Locations, 90+ cities, 47+ countries (as of 2026).
- Caching = bringing faraway data closer to you so the next request is fast.
- CloudFront = AWS CDN that uses Edge Locations to deliver cached content; also used by Route 53 and Global Accelerator; protects against DDoS attacks by default.
- First request comes from the origin server (slow); later requests come from the nearest Edge Location (fast). Netflix works the same way.
- Local Zone = like an Availability Zone (full compute, storage, networking) but located closer to big cities for ultra-low latency.
- Use Local Zones for gaming (single-digit latency), live video production (audio-video sync), and financial/trading platforms (sub-millisecond latency).
- Full hierarchy: Region → Availability Zone → Edge Location / Local Zone. Regions are biggest, AZs give high availability, Edge Locations cache content, Local Zones give ultra-low latency near cities.
- If a client's website is slow for international users, the recommendation is CloudFront and its Edge Locations.

---

# Week 1 — Expanded Notes (Videos 10–18)

**Course:** Cloud Computing (CLC403) | **Instructor:** Abdul Hadi | **DigiSkills DSTP 3.0 Batch 05** (started Dec 01, 2026)

These are expanded notes for videos 10 to 18 of Week 1: the AWS Free Tier and account setup, the Shared Responsibility Model, the Management Console, building a career in cloud computing, and EC2 — its instance types and pricing models. Each video has its own section with a definition, a detailed explanation, a real-life example, key terms, and an exam point to remember.

---

## 10. AWS Free Tier and Account Setup
**Duration:** 00:09:05 | **Video:** https://www.youtube.com/watch?v=PYYbgvbQYXc

### Definition

The AWS Free Tier is AWS's free offer for new users. It lets you create an AWS account and use many AWS services for free, within set limits, so you can learn and practise without paying. To create the account you need an email address that has never been used on AWS before, and a Visa or MasterCard with a small balance in it, which AWS uses to verify your identity.

### In Detail

Before you do any practical work in this course, you need your own AWS account. A normal AWS account is a paid account — you use a service and AWS charges you for it. But for first-time users, AWS offers a free tier account, which is the safe way to learn. You get real AWS services, a real console, and real practice, but your bill stays at zero as long as you stay inside the free limits.

**What you need before you start**

You need two things. First, an email address that has never been used on AWS before. If you have already created an AWS account with an email, you cannot use that same email again to get a new free tier. So use a fresh email address — for example, your personal Gmail that you have not used on AWS yet. Second, you need a Visa or MasterCard debit or credit card with a small balance in it. AWS uses the card for identity verification. Many students worry about this: "If the account is free, why does AWS need my card?" The answer is simple. A card proves you are a real person, and it also gives AWS a way to charge you if you ever use a service beyond the free limits. AWS does not charge the card for free tier use. It only places a small temporary verification hold, which is released.

**The offer shown in the video**

In the offer shown in this video, AWS gives $200 in credits. The first $100 is given when the account is created. The next $100 is given after you complete certain activities, which are explained in Video 12. The account is valid for 6 months. If you do not want to continue after 6 months, the account is automatically disabled and closed, and you do not have to pay extra charges. Keep in mind that AWS changes its free tier offers from time to time. The figures in this video are the ones shown at the time of recording — always check the current offer on the AWS website when you sign up. The idea stays the same: a limited free period to learn and practise.

**Step-by-step account setup**

1. **Go to the AWS sign-up page.** Open aws.amazon.com and click "Create an AWS Account" or "Sign up". The page shows a short description of the free tier and a comparison between a free tier account and a paid plan.
2. **Enter the root user email and account name.** The signup page asks for the root user email address and an AWS account name. The root user is the main user of the account — the user with the highest power. The root user is created first, and then you can create other users and groups. Because the root user can do everything, including closing the account and changing billing, keep it secure. You will not use it for daily work later — that is what IAM users are for.
3. **Verify your email with an OTP.** AWS sends a one-time password (OTP) to your email address. Enter that code to prove the email belongs to you.
4. **Set a strong root user password.** Choose a long password with capital and small letters, numbers, and a special character. Do not reuse a password from another website, and do not share this password with anyone.
5. **Choose the plan.** AWS asks whether you want the free plan or a paid plan. Choose the Free Plan. This is the basic support plan, and it is enough for learning.
6. **Enter your personal details.** Fill in your name, phone number, country or region (for example, Pakistan), address, and postal code. The instructor recommends using the same address that is on your card, so the next step is easier.
7. **Add your card.** Enter your card number and billing address. If the billing address on the card is different from the address you entered, you can add a new address; otherwise you can use the same address. AWS takes some time to verify the card. This step can take a few minutes — be patient and do not refresh the page again and again.
8. **Verify your phone number.** AWS may ask you to verify your phone number with a code sent by SMS or an automated call.
9. **Wait for activation.** After activation, AWS sends a "Welcome to AWS" email, usually within a couple of minutes. From there you can open the AWS Management Console and start using AWS.

**Protect the account the same day — two things you must do first**

Creating the account is only half the job. Before you launch any server or touch any service, do these two things.

**1. Set up a budget alert.** This is very important. A budget alert tells you if your spending goes above a limit you set, so a mistake does not turn into a surprise bill. Go to Billing and Cost Management, open the Budgets dashboard, and create a budget using a template. Choose the "zero spend" budget, so you get an alert if your cost goes above $0. You can add up to 10 email addresses to receive the alert — add your own email and, if you like, a second email you check often. The alert does not stop the spending by itself; it warns you early so you can act. The habit to build is this: check your billing dashboard every time you finish practising.

**2. Turn on MFA for the root user.** The root user has full control of the account, so protect it with MFA (Multi-Factor Authentication). MFA means that even if someone learns your password, they still cannot log in without a second code from your phone. Search for IAM in the console and choose "Add MFA for Root User". Give your mobile device a name and select the Authenticator app option. Install an app such as Google Authenticator, Duo Mobile, or Authy from the Play Store, scan the QR code shown on screen, and enter the two codes from the app to finish setup. After this, every login will ask for a code from your authenticator app. It takes two minutes to set up and it is the single most important security step for your account.

**Staying free — the habits that save you money**

The free tier is free only inside its limits. If you use a service beyond the free tier, AWS charges you. So build three habits from day one. First, always set up the zero-spend budget alert right after creating the account, as described above. Second, if you use a service beyond the free tier for practice, delete it as soon as you are done — stop the instance, delete the storage, release the IP. A server you forgot about is the most common reason students get a bill. Third, check the billing dashboard regularly, even when you think you used nothing. A two-minute check is cheaper than a surprise charge.

### Real-Life Example

A student in Faisalabad wants to learn AWS. He has a Gmail address he has never used on AWS and a debit card from his bank with a small balance. He signs up, verifies his email with the OTP, chooses the Free Plan, enters his home address (the same address that is on his card), and adds the card. Within a few minutes he gets the "Welcome to AWS" email. Before launching anything, he sets a zero-spend budget alert and turns on MFA on the root user with Google Authenticator on his phone. Now he can practise EC2, S3, and the other services from this course without worrying — and if he ever crosses $0 by mistake, the alert email reaches him before the bill grows.

### Key Terms

- **Free Tier:** AWS's free offer for new users — use many services for free within set limits.
- **Root user:** The first and most powerful user of an AWS account. It can do everything, so keep it secure and do not use it for daily work.
- **OTP (One-Time Password):** A short code sent to your email or phone for verification, valid only once.
- **MFA (Multi-Factor Authentication):** A second login step — a code from an app on your phone — in addition to your password.
- **Budget alert:** A warning you set in Billing and Cost Management that emails you when spending crosses a limit you chose, such as $0.
- **IAM (Identity and Access Management):** The AWS service for managing users, permissions, and MFA.
- **Billing and Cost Management:** The console area where you see your usage, credits, and bills.

### Remember / Exam Point

- A free tier account needs a fresh email (never used on AWS before) and a Visa or MasterCard for verification — the card is for identity checks, not for free tier charges.
- The offer in the video: $200 in credits ($100 at signup, $100 more after completing activities), valid for 6 months; the account closes automatically after that if you do not continue.
- The root user has full power — never use it for daily work, and always enable MFA on it.
- Always set up a zero-spend budget alert right after creating the account, so an accidental charge is caught early.
- If you use a service beyond the free tier, delete it as soon as you are done.

---

## 11. AWS Shared Responsibility Model
**Duration:** 00:08:04 | **Video:** https://www.youtube.com/watch?v=QScpEZTdjq4

### Definition

The Shared Responsibility Model is the rule that divides security work between AWS and the customer. It has two parts: **Security OF the cloud** — the security of the cloud infrastructure itself — is AWS's responsibility. **Security IN the cloud** — the security of what you build and store inside the cloud — is the customer's responsibility. In short, AWS protects the cloud, and you protect what you put in the cloud.

### In Detail

When you use any cloud provider — AWS, Azure, or GCP — the provider does not take over all of your security. The work is shared. Many beginners think that because their data is on AWS, AWS is responsible for all of it. That is wrong, and it is one of the most common misunderstandings in cloud computing. This model draws a clear line so you know exactly which side of the line each job sits on.

**Security OF the cloud — AWS's side**

AWS is responsible for the security of the hardware infrastructure and all the service layers through which it provides you services and instances. That means the physical data centers, the buildings, the power supply, the cooling, the physical security guards and locks, the network hardware, and the virtualization software that divides big servers into smaller ones. It also means AWS keeps its own services — such as EC2, S3, and IAM themselves — secure and available, enforces the policies it provides, and makes sure its own employees do not have access to your credentials in plain text. You never see these things and you never manage them. You cannot walk into an AWS data center, and you do not need to — that is AWS's job.

**Security IN the cloud — your side**

When you create a server, the security of its operating system, your application, your data, and your access controls — who has been given what access — is your responsibility. AWS gives you a working server, but it does not patch your operating system for you, it does not fix your application's bugs, and it does not decide who in your team may read your files. That is your work.

The instructor explains it with a building example. AWS is like the building owner, responsible for the whole building, its maintenance and upkeep — the walls, the roof, the main gate, the electricity. You are the tenant of one room in that building. What goes inside your room, and the security of that room — its locks, alarms, and cameras — is your responsibility. If someone breaks into the building through a weak main gate, that is the owner's fault. If someone walks into your room because you left the door open, that is your fault.

**The line moves with the service model**

The line between AWS and the customer is not fixed — it moves depending on which service model you use. This connects directly to Videos 5 and 6 (IaaS, PaaS, SaaS). With IaaS, such as EC2, you manage the most: the operating system, the runtime, the application, and the data. With PaaS, such as Elastic Beanstalk, AWS manages the operating system and runtime too, so your side gets smaller. With SaaS, such as Gmail or Amazon QuickSight, AWS manages almost everything and you manage only your data and your settings. The more the provider manages, the less is left for you — but your data and your access controls are always yours, in every model.

| Layer | IaaS (e.g. EC2) | PaaS (e.g. Elastic Beanstalk) | SaaS (e.g. QuickSight) |
|---|---|---|---|
| Physical hardware, network, data center | AWS | AWS | AWS |
| Virtualization | AWS | AWS | AWS |
| Operating system | **You** | AWS | AWS |
| Runtime / middleware | **You** | AWS | AWS |
| Application | **You** | **You** | AWS |
| Data | **You** | **You** | **You** |
| Access control (who can do what) | **You** | **You** | **You** |

**Your responsibilities through IAM**

IAM (Identity and Access Management) is where most of your security work happens. When you create an AWS account, a root account is created first. AWS and the industry recommend that you do **not** use the root account for daily use, and that you add Multi-Factor Authentication (MFA) to every account. Instead, create IAM users — give every person their own user account. It is not recommended to share one account between several users, because then you cannot tell who did what, and you cannot remove one person's access without affecting everyone else.

Give each user the **least privilege** — only the permissions they actually need for their job. If someone only works with S3, give them only S3 permission. If someone only works with EC2, give them only EC2 permission. Never give a basic user administrator access "just in case". Change your credentials, such as passwords, regularly, and keep MFA enabled on every account. In a professional environment, keep auditing and access logging switched on through **CloudTrail**, which records who did what in your account. (CloudTrail and auditing are covered in detail in upcoming lectures.)

**Where do security breaches usually come from?**

It is very unlikely that a security problem comes from AWS's own infrastructure. AWS spends enormous amounts of money on the security of its data centers. Most security issues come from the customer side — misconfigurations, open security policies, or credentials that were never rotated. Because of this, many accounts get compromised every day or every month.

The common mistakes are simple and avoidable. Many people expose their API keys or credentials on GitHub by mistake — for example, they push code that contains a secret access key, and automated bots find it within minutes. When you learn to run EC2, do **not** leave SSH port 22 open to everyone (0.0.0.0/0) all the time, and do not give admin access to every user. The same kind of mistakes happen with S3: users give basic end users administrator access, or make a storage bucket public by mistake, which leads to hacking and compromised accounts. The lesson is blunt: in the cloud, the biggest risk is usually not the provider — it is the customer leaving a door open.

**AWS's side of IAM**

AWS is responsible for keeping the IAM service itself secure and available, for properly enforcing and applying the policies it provides, and for maintaining all the infrastructure — hardware and network — behind it. AWS is also responsible for making sure its own employees do not have access to your credentials in plain text. Your passwords and keys are stored in encrypted form, and even AWS staff cannot read them.

### Real-Life Example

A small online shop in Lahore runs its website on an EC2 server and stores product photos in S3. One day the shop's data is stolen. The owner blames AWS — but the investigation shows the cause was on the customer's side: the shop had given a junior employee full administrator access, and that employee's password was weak and had no MFA. Worse, the shop's SSH port 22 was open to the whole internet. AWS's data center was never broken into; the "door of the room" was left open. If the shop had followed the model — MFA on every account, least privilege for each user, and port 22 open only to the owner's own computer — the attack would have failed. AWS protects the building; the shop must lock its own room.

### Key Terms

- **Shared Responsibility Model:** The division of security work between AWS and the customer.
- **Security OF the cloud:** AWS's responsibility — the physical infrastructure, hardware, network, and the services themselves.
- **Security IN the cloud:** The customer's responsibility — the operating system, application, data, and access controls.
- **IAM (Identity and Access Management):** The AWS service for creating users and controlling who can do what.
- **Least privilege:** The rule of giving each user only the permissions their job actually needs, nothing more.
- **MFA (Multi-Factor Authentication):** A second login step, such as a code from an authenticator app, in addition to the password.
- **CloudTrail:** The AWS service that records who did what in your account, used for auditing and access logging.
- **0.0.0.0/0:** A network address that means "everywhere on the internet". Opening a port to it means anyone in the world can try to reach that port.

### Remember / Exam Point

- Security OF the cloud = AWS. Security IN the cloud = you.
- Never use the root account for daily work; use IAM users instead, one account per person.
- Least privilege: give each user only the permissions their job needs.
- Enable MFA on every account and rotate passwords regularly.
- Never leave port 22 open to the whole internet, and never give admin access to basic users.
- Most cloud security incidents are caused by customer misconfigurations, not by AWS.
- The responsibility line moves with the service model: you manage the most in IaaS, less in PaaS, and least in SaaS — but your data and access controls are always yours.

---

## 12. AWS Management Console Navigation
**Duration:** 00:09:12 | **Video:** https://www.youtube.com/watch?v=fPACM6TVXEA

### Definition

The AWS Management Console is the web-based control panel for your AWS account. You open it in your browser, and from it you can search for services, create and manage resources, check your costs and credits, and see the health of AWS services. This video is a guided tour of the console home screen, so you are not confused by everything shown there.

### In Detail

This video uses the same free tier account created in Video 10. When you first log in, the console home screen already shows many things — widgets, menus, and numbers — and it can feel crowded. The video explains them one by one, so you know where everything is before you start launching servers.

**The widgets on the home screen**

- **Recently visited:** Every service you visit in the console is added here. The most recent service is at the top and the oldest at the bottom, so you can quickly jump back to services you use often. After a few days of practice, this becomes your shortcut list — EC2, S3, IAM, and Billing will sit at the top.
- **Applications:** If you create an application using tags or Systems Manager, all its resources are shown in this widget. For a beginner this widget is usually empty, and that is normal.
- **Welcome to AWS:** If you have a question, you can go here to get started with AWS certifications and training, and the AWS Builder Center, where you can visit blogs and learning resources. It is a good starting point when you want to know what to learn next.
- **AWS Health:** This gives you an overview of AWS outages, and tells you whether the infrastructure or services you have hosted on AWS are affected by an outage. If your website suddenly stops working, check here first — the problem may be on AWS's side, not yours.
- **Cost and Usage:** Here you can see your credits — how much credit you have and until when the account and credits are valid. For a free tier account, this is the widget to watch. It tells you how much of your $200 credit is left and how many days remain in the 6-month period.
- **Stay up to date:** If you already know AWS well and want to read advanced topics, you can visit the blogs here. They are free and useful for further learning.
- **AWS Explore:** This is very useful. It shows activities, and each activity has a reward. As mentioned in Video 10, AWS gives $100 on the spot and the second $100 after completing activities. Each completed activity earns you a $20 reward. For example, because the cost budget was created in the previous lecture, $20 was awarded for it. So the activities are not just learning — they directly unlock your remaining credit. Do them early.
- **Security:** Shown in detail on a paid plan. It gives you security recommendations for your account.
- **Latest announcements and AWS blog posts:** AWS news and updates from the official website, at the bottom of the screen.

**Other important parts of the console**

- **Trusted Advisor:** A service that gives you recommendations on how to manage your infrastructure better and keep your costs as low as possible. It checks things like unused resources and security settings. It is covered in detail in upcoming lectures.
- **Service search bar:** AWS has more than 200 services, so the search bar is very important. Just type the name of a service — for example EC2 or S3 — and it appears. You do not need to memorise where every service lives; the search bar is the fastest way to reach it. If you do not remember the exact name but know the category, use the Services menu, where all services are listed by category. For example, under the Database category you can find RDS.
- **Regions:** Regions are very important because some AWS services change with the region. The instructor is in the Europe (Stockholm) region in this video. If you create an EC2 server in one region and then change your region, you will not see that server unless you change the region back. So always double-check your region before doing any work. This is the single most common beginner mistake in the console: "I created a server, but it disappeared." It did not disappear — you are looking in the wrong region. For users in Pakistan, ap-south-1 (Mumbai) usually gives the lowest latency, as explained in Video 8.
- **Account details:** On the right side you can see your plan status — whether your free plan is active, how many credits are remaining and how many days are left. Below that you can find your account ID and account name. The account ID is auto-generated by AWS. Your account ID is sensitive information — do not post screenshots of it publicly.
- **Tags:** Tags are an optional extra you can add to any service. They are used to label things — for example, whether a server is for the development, staging, or production environment. Tags help you organise your infrastructure and understand its cost. A good habit is to tag every resource you create with at least an Environment tag and a Project tag.
- **Resource Groups and Tag Editor:** Using tags, you can create resource groups. For example, if you have three types of infrastructure — development, staging, and production — you can separate them into three resource groups, so you always know which service and infrastructure belongs to which group. When your account grows to dozens of resources, this is how you stay organised instead of scrolling through a long list.
- **Amazon Q:** At the top of the console there is a purple icon for Amazon Q, AWS's AI chatbot. If you have a question after a lecture, ask Amazon Q first, because it has all the AWS documentation and can explain things and point you to the right documentation. For example, you can ask it to list your S3 buckets with the tag value "production". It gathers information from the AWS website and answers. In the demo, the account has no S3 buckets yet, so it correctly reports that it found none — but in a live account with the right permissions, it can list your resources for you. Think of Amazon Q as a teacher who has read the whole AWS manual and can also look inside your account.

**Console walkthrough — a first tour in order**

If you have just created your account, walk through the console in this order: first, check the top-right corner — confirm your account name, your region, and your plan status. Second, open Cost and Usage and confirm your credits and the expiry date. Third, open AWS Explore and start the activities to unlock the second $100. Fourth, use the search bar to open EC2 and look around without launching anything yet. Fifth, open IAM and confirm that MFA is turned on for the root user. Doing this tour once makes every later lecture easier, because you already know where things are.

### Real-Life Example

A student logs in to the console for the first time and the screen looks full of boxes and numbers. He follows the tour: he checks the top-right corner and sees his free plan is active with $100 credit and about 180 days left. He opens AWS Explore, sees the list of activities, and notices that the budget he created in Video 10 already earned him a $20 reward — his credit is now $120. Then he types "EC2" in the search bar, opens the EC2 dashboard, and sees that no instances are running yet. He also checks the region selector and changes it to ap-south-1 (Mumbai), because it is closest to Pakistan. In ten minutes he knows where his credits are, how to earn the rest, and where to find any service — so when the next lecture says "open EC2", he is not lost.

### Key Terms

- **AWS Management Console:** The web-based control panel for managing your AWS account and services.
- **Widget:** A small box on the console home screen that shows information about one thing, such as recently visited services or cost and usage.
- **Region selector:** The control at the top of the console where you choose which AWS region you are working in.
- **Account ID:** A unique number auto-generated by AWS for your account.
- **Tag:** A label (a key and a value, such as Environment = Dev) that you attach to a resource to organise it and track its cost.
- **Resource Group:** A collection of resources grouped together using tags, such as all development resources in one group.
- **Amazon Q:** AWS's AI chatbot in the console. It answers questions from AWS documentation and can look up your resources.
- **Trusted Advisor:** An AWS service that gives recommendations to improve your infrastructure and lower your costs.
- **AWS Health:** The console view that shows AWS outages and whether your services are affected.
- **AWS Explore:** The console section with activities that earn rewards — each completed activity earns a $20 reward toward the second $100 of credit.

### Remember / Exam Point

- The console home screen is made of widgets: Recently visited, Applications, Welcome to AWS, AWS Health, Cost and Usage, AWS Explore, Security, announcements, and blogs.
- Use the search bar when you know a service name; use the Services menu by category when you only know what kind of service you need.
- Always check your region first — resources created in one region are invisible in another.
- AWS Explore activities earn $20 rewards each, which unlock the second $100 of free tier credit.
- Tags (dev / staging / production) help you organise resources and track costs.
- Amazon Q is your first place to ask AWS questions — it can read the documentation and even list your resources if you have the right permissions.

---

## 13. Building a Career in Cloud Computing - Part I
**Duration:** 00:07:21 | **Video:** https://www.youtube.com/watch?v=GhzpsA7u-RI

### Definition

A career in cloud computing means earning your living by building, running, and securing applications on cloud platforms such as AWS, Azure, and GCP. This video explains the jobs available, the freelancing work you can do, the skills you need alongside cloud knowledge, the portfolio projects that prove your skills, and a simple four-step career plan to follow.

### In Detail

Cloud computing is a very advanced field, and along with learning it, it is important to understand what career opportunities it offers. Learning the technology without knowing where it leads is like walking without a destination. This video gives you the map: the jobs, the freelance work, the skills, and the plan.

**Jobs in cloud computing**

Once you understand AWS foundations and practise the skills while building evidence of your work, these jobs become available, depending on your location:

- **Cloud Support / Cloud Help Desk:** Supporting customers with their cloud dashboards, cloud performance, and different cloud operations. This is often the entry point into the field — you solve real customer problems every day, which teaches you the platform fast.
- **Junior and Senior Cloud Engineers:** Working with a cloud provider (AWS, Azure, or GCP) to keep your company's applications live using different cloud services. You build and maintain the infrastructure that the company's applications run on.
- **Cloud Administrator and SysOps Engineers:** Almost the same idea — you are given environments on a cloud provider, or you create them yourself, and you give maximum help to your customers inside the cloud. SysOps (Systems Operations) focuses on running systems reliably day to day.
- **Solutions Architect (Associate and Professional):** A more advanced role. After about 7 to 10 years of experience, you can apply for this. You design architectures in the cloud and on-premises, and you work on advanced topics such as how an architecture adapts to incoming load. You are the person who decides how the whole system fits together.
- **DevOps Engineers and Platform Engineers:** These roles sit between development and operations. You build the pipelines and platforms that let developers ship code quickly and safely.
- **Cloud Security Analysts:** Cloud also needs a lot of security, so there are different security fields and paths you can study — protecting cloud accounts, data, and networks.

The common thing in all of these roles is that you need a basic to intermediate understanding of cloud computing. Nobody expects a beginner to know everything. The foundation — EC2, S3, VPC, IAM, and the ideas in this course — is the entry ticket for all of them.

**Freelancing — start small, then grow**

You do not need to wait for a job. Freelancing lets you earn while you learn, and the work grows with your skill.

Starter gigs — work you can do early, with foundation-level knowledge:
- Helping a customer set up an AWS account or enable MFA.
- Working with EC2 servers — launching them, configuring them, and keeping them running.
- Deployments — putting a client's website or application live on the cloud.
- Creating SSL certificates so a website runs on secure HTTPS.
- On S3: building a static website for a client, or setting up backups, snapshots, and backup lifecycle management.

High-value services — work you can offer once your skills grow:
- Monthly AWS health checks and security assessments — reviewing a client's account and telling them what is wrong and what to fix.
- VPC design — deciding the network, IP addresses, and layout for an application that will be deployed in the cloud.
- Monitoring, logging, incident runbooks, and handovers — the operational work that keeps a business running and documents how to handle problems.

**Migration work**

Some customers still use on-premises servers. If they want to shift to the cloud, you can help them migrate their workloads from physical on-premises servers to cloud servers. Migration is a big, well-paid area of work, because companies cannot simply switch off their old servers one day and switch on the cloud the next — someone has to plan the move, move the data, test everything, and make sure nothing breaks.

**Your portfolio — proof, not just certificates**

To target all of this, you need a portfolio. Your portfolio projects should prove that you can actually do the work. A certificate says you passed a test; a project says you built something real. Some basic projects suggested in this video are: a secure AWS account setup, an S3 static website, a 3-tier VPC design, EC2 and EBS snapshots, and operations, monitoring, and cost review. Most of these topics are covered practically in detail in upcoming sections of this course, so you will build them as you learn. Put each project on GitHub, write a short explanation of what you built and why, and add the link to your CV and freelance profiles.

**Skills you must have alongside cloud**

Cloud knowledge alone is not enough. These skills sit next to it and make you employable:

- **Linux and networking:** You must know how to work in Linux, because EC2 and S3 work uses Linux a lot. You also need a basic understanding of networking, which becomes important in the VPC section. With good intermediate networking knowledge, you can excel in cloud much faster.
- **Security best practices:** Least privilege, encryption, and login security — the same ideas from the Shared Responsibility Model in Video 11.
- **Automation:** Creating simple automation scripts with Bash or Python, so you do not repeat the same manual steps a hundred times.
- **Infrastructure as Code (IaC):** Writing code to create infrastructure in AWS or any other cloud provider without going to the console — for example Terraform and AWS CloudFormation. You write the code once and can create the same infrastructure again and again. This is one of the most valuable skills in the field.
- **Operations:** Understanding logging, finding errors, debugging, and incident management — what to do when something breaks at 2 a.m.

**A practical career plan — four steps**

A simple, generic plan with clear steps:

1. **Set a goal** — decide which kind of job you want to apply for. "Cloud engineer" is a goal; "I want to learn cloud" is not. Pick a role and learn toward it.
2. **Build evidence** — portfolio projects, practical implementations, and articles you write about your implementations. Writing about what you built teaches you twice and shows employers how you think.
3. **Validate your skill** — once you have a good, practical portfolio, it is recommended (but optional) to get AWS certifications. There are foundational, associate, professional, and specialty level certifications. Note the order: certification comes after the portfolio, not before it.
4. **Outreach** — once you have completed these stages, start applying for jobs and start your freelance work. Apply on job boards, on LinkedIn, and on freelance platforms — and keep building while you apply.

### Real-Life Example

A student in Pakistan finishes this course and wants to earn. He does not wait for a job advertisement. First, he sets a goal: Junior Cloud Engineer, with freelancing on the side. He builds evidence: a secure AWS account setup with MFA and a zero-spend budget, an S3 static website for his own portfolio, and a 3-tier VPC design — all on GitHub with short write-ups. Then he validates: he takes the AWS Cloud Practitioner (foundational) certification. Then he starts outreach: he offers small gigs — account setup, MFA, and S3 websites for small businesses — and applies for cloud support roles. His first clients are small shop owners who need a website but do not know what AWS is. Within a year, he moves from starter gigs to VPC design and monthly health checks, which pay far more — because each step of the plan built on the one before it.

### Key Terms

- **Cloud Engineer:** A person who builds and maintains applications and infrastructure on a cloud platform.
- **Solutions Architect:** A senior role that designs the overall architecture of systems in the cloud and on-premises.
- **SysOps Engineer:** A systems operations engineer who runs cloud environments reliably day to day.
- **DevOps Engineer:** A role that connects development and operations, building pipelines that ship code quickly and safely.
- **Freelancing:** Working independently for different clients, usually through online platforms, instead of one employer.
- **Portfolio:** A collection of real projects that proves you can do the work.
- **Infrastructure as Code (IaC):** Creating cloud infrastructure by writing code (for example Terraform or CloudFormation) instead of clicking in the console.
- **Migration:** Moving workloads from on-premises servers to the cloud.
- **SSL certificate:** A certificate that enables secure HTTPS connections for a website.
- **Runbook:** A written document that explains step by step how to handle a known problem or incident.

### Remember / Exam Point

- Every cloud role needs at least a basic to intermediate understanding of cloud computing.
- Solutions Architect is a senior role — it normally needs around 7 to 10 years of experience.
- Freelancing can start small (account setup, MFA, SSL, S3 websites) and grow into high-value work (VPC design, health checks, security assessments, migration).
- Your portfolio must prove you can do the work — projects, not just certificates.
- Linux, networking, security best practices, Bash/Python automation, Terraform/CloudFormation, and operations skills make you stand out.
- Career plan order: set a goal → build evidence (portfolio) → validate with certifications (optional) → outreach and apply.

---

## 14. Introduction to EC2
**Duration:** 00:07:18 | **Video:** https://www.youtube.com/watch?v=7ig2QnXyPos

### Definition

EC2 stands for Elastic Compute Cloud. It is AWS's service that gives you a virtual server in the cloud — a computer with a processor, RAM, storage, and a network connection, which you rent by the hour. In easy words, EC2 is the same as a physical server you buy, except you do not buy it, you rent it, and you can change its size or delete it whenever you want.

### In Detail

EC2 is the most important compute service in AWS, and it is the service you will use most in this course. Almost everything you learn later — security groups, key pairs, Linux, storage — happens on an EC2 instance. So it is worth understanding clearly what an instance is and how it behaves.

**What an EC2 instance is**

An EC2 instance is a virtual server. It has a processor (CPU), memory (RAM), storage, and a network connection attached to it. You also get extra options, such as attaching an SSD or a hard disk, or a private or public IP address. You create an instance from the EC2 dashboard in the Management Console, using the orange "Launch instance" button. **Instances are region-dependent:** if you create an instance in one region, it will not show in another region, so always double-check your region before you panic about a missing server.

**The car rental example**

The instructor explains EC2 with a car rental example. If you visit another city for tourism for 2, 3, or 5 days, it does not make sense to buy a car by paying the full price upfront. Instead, you rent a car for those days and return it. EC2 works the same way: it gives you a server according to your needs and charges you per hour. The more hours you use it, the more you pay. And just like a rental car, you can choose a small car or a big car depending on your trip — a small instance for a small project, a large instance for a heavy workload.

**Key features of EC2**

1. **Resizable capacity:** If your traffic is low or your project is small, use a small instance. If your project grows and you get more customers, you can increase the server, add extra resources, or create more servers. You are never stuck with the size you started with. This is what "elastic" means in the name Elastic Compute Cloud — the capacity stretches and shrinks with your need.
2. **Multiple instance types:** Different applications need different things. Some need high computing power, some need high memory, and some need high input-output storage access. AWS provides different instance types for all of these. Choosing the right type is covered in Videos 15 and 16.
3. **Full control:** You have configuration control from the operating system level to the software level. If you need custom operating system settings or a specific version of a software, you can do anything with that server. This is the IaaS idea from Video 5: AWS gives you the hardware and virtualization, and everything above that is yours to control.
4. **Pay for what you use:** AWS bills you per hour. You pay only for the hours you use. There is no charge for a server that does not exist — when you delete it, the billing stops (except for storage and IPs you left behind, explained below).

**What you can use EC2 for**

- **Web hosting:** Frontend, backend, or full-stack applications. A website for a business, a portfolio site, or a web app — all of these can run on EC2.
- **Application servers:** Web application backends and mobile application backends. The part of the app the user never sees — the logic, the database connections — runs here.
- **Development and testing environments:** For example, a university final year project — the cost is very low, you can use it for a few hours and then delete it. This is ideal for students: spin up a server, test your project, show it to your teacher, then delete it.
- **Batch processing:** Tasks that are collected and processed batch by batch in professional life — for example, processing thousands of uploaded files overnight.
- **Custom databases:** AWS also provides databases like RDS, but sometimes your application is not compatible with AWS databases, so you can host a database on EC2 yourself. You get full control, but you also take on the work of managing it.
- **Machine learning and data analysis:** You can run machine learning models using EC2's CPU and memory, and run different data analysis techniques. For heavy ML training, GPU instance types exist (covered in Video 16).

**How EC2 connects with other AWS services**

EC2 does not work alone. You can attach S3 storage to EC2, attach a relational database service (RDS), place it inside a Virtual Private Cloud (VPC), control access to it with IAM, and monitor everything happening on it with CloudWatch. All of these are discussed in upcoming lectures. The point to remember now is that EC2 is one piece of a bigger system: the server is the center, and storage, database, networking, security, and monitoring connect to it.

**EC2 lifecycle**

An instance passes through states from creation to deletion: Launch → Running → Stopped → (start again) → Terminated.

- First the instance is **launched**, then it goes into the **running** state, which means you can connect to it and work on it.
- If you want to close the server for a while, you can put it in the **stopped** state, and start it again later from the stopped state. The data on its attached storage stays safe while it is stopped.
- If you want to delete it, you **terminate** it at the end. Termination is permanent — the instance is gone.

On the EC2 dashboard you can filter instances by state — running, stopped, or terminated — and launch a new instance from there. (The lifecycle states are covered in full detail in Video 22.)

**Billing and the stopped state — a common misunderstanding**

When an instance is stopped, you stop paying the per-hour compute charge, but you still pay for the attached storage (EBS volumes) and any Elastic IP attached to it. Your cost only ends completely after termination, once you have also deleted the attached storage and released the public IP. Many beginners stop an instance, think the billing has ended, and then wonder why a small charge appears. The rule is: stopped means the computer is off, but the hard disk is still rented. Only deleting the disk ends that charge.

### Real-Life Example

A final-year student in Faisalabad builds a web application for his project. Buying a server for 2 to 3 lakh rupees makes no sense for a project he will show for one semester. Instead, he launches a small EC2 instance, installs his application on it, shows it to his teacher and classmates, and then terminates the instance. His total cost is a few rupees — the price of a few hours of a small server. It is exactly like renting a car for a 3-day trip instead of buying one: he paid only for the time he used it, and when the trip was over, he returned it.

### Key Terms

- **EC2 (Elastic Compute Cloud):** AWS's virtual server service — a rented computer in the cloud.
- **Instance:** One virtual server running on EC2.
- **Elastic:** Able to stretch and shrink — you can resize an instance or add more instances as demand changes.
- **vCPU:** A virtual CPU — one processing unit of an EC2 instance.
- **EBS (Elastic Block Store):** The hard disk storage you attach to an EC2 instance.
- **Elastic IP:** A static public IP address that stays attached to your resource until you delete it.
- **Running / Stopped / Terminated:** The main states of an instance's life — working, paused, and deleted.
- **CloudWatch:** The AWS service that monitors your resources and collects logs and performance data.

### Remember / Exam Point

- EC2 = Elastic Compute Cloud — a virtual server in the cloud with CPU, RAM, storage, and network.
- EC2 is like renting a car: you pay only for the time you use it.
- Four key features: resizable capacity, multiple instance types, full control, pay for what you use.
- Instances are region-dependent — always check your region.
- Lifecycle: launch → running → stopped → terminated.
- Stopping an instance stops the compute charge, but storage charges continue. Terminate (and delete attached storage and IPs) to stop all charges.

---

## 15. EC2 Instance Types and Selection Part I
**Duration:** 00:05:23 | **Video:** https://www.youtube.com/watch?v=wAQ4FtwgbAA

### Definition

An EC2 instance type is the size and shape of a virtual server — how much CPU, memory, storage, and network power it has. AWS offers many instance types because different applications need different things: some need more CPU, some need more memory, and some need a balance of both. Choosing the right instance type means matching the server to what your application actually uses most, so you neither run out of power nor pay for power you never use.

### In Detail

AWS provides the smallest instances as well as the largest. You should not create an instance so small that it cannot run your workload, and not so large that it costs you too much. You need to find the middle ground — the right size for your workload. This video teaches you how to read instance type names and introduces the first three families: general purpose, compute optimized, and memory optimized. Video 16 covers the rest.

**How to read an instance type name**

Instance type names look confusing at first, but they follow a simple pattern. Take the example **t3.micro**:

- The first letter is the **instance family** — for example T, M, C, R, I, and many others. The family tells you what the instance is good at.
- After the family letter comes the **generation** — 1, 2, 3, and so on. A higher generation usually means newer hardware and better performance for the price.
- Then there is a dot, which is always there.
- At the end is the **size**.

So t3.micro means: T family, 3rd generation, micro size. An m5.large means: M family, 5th generation, large size. Once you know the pattern, you can read any instance type at a glance.

**Sizes, smallest to largest**

nano, micro, small, medium, large, xlarge, 2xlarge — and nowadays AWS provides instances even larger than 2xlarge. Each step up roughly doubles the CPU and memory. A micro is suitable for a tiny test server; a 2xlarge is a serious production machine. The free tier uses t2.micro or t3.micro — the smallest sizes — which is why they cost nothing inside the free tier.

**General purpose — T and M families (balanced workloads)**

General purpose instances give you a balanced mix of CPU, memory, and networking. Nothing is extreme; everything is even. They suit applications that do not lean heavily in one direction.

- **T family:** Best for development applications and testing at the lowest cost. It has the lowest price and is best for small tasks and development/test environments. The T family is also the family used by the free tier, which is why students meet it first. It is ideal when your server is idle much of the time and only bursts into activity now and then — for example, a student project server or a small test website.
- **M family:** Best for a web application or mobile application backend that receives proper traffic and needs to be stable. Where you have a balanced workload and steady traffic, the M family is best. Think of a small business website that gets visitors all day: it needs steady CPU and steady memory, and the M family gives exactly that.

**Compute optimized — C family**

C stands for compute optimized. You get much more CPU performance compared to memory — the number of CPU cores is higher compared to memory. Best for batch processing, gaming servers, media transcoding, simulations, or any application where the CPU is consistently used at 100%. If your application is doing heavy calculations all the time — converting video files, running a game world, crunching numbers — the CPU is the bottleneck, and the C family gives you more of it per rupee. Giving such an application a memory-heavy instance would waste money on RAM it never uses.

**Memory optimized — R and X families**

Here you get much more RAM compared to CPU — the number of gigabytes of memory is much higher in comparison to the CPU. Best for:

- Creating a relational database yourself,
- Cache servers like Redis or Memcached,
- Big data workloads,
- Real-time analytics.

In short, any application that consumes a lot of memory. A database, for example, keeps a large part of its data in memory so it can answer queries fast. If the RAM is too small, the database slows down badly. So for databases and caches, you buy RAM first and CPU second.

**Comparison table**

| Family | Category | What it gives most | Best for |
|---|---|---|---|
| T | General purpose | Balanced, lowest cost | Development, testing, small tasks |
| M | General purpose | Balanced, stable | Web/mobile backends with steady traffic |
| C | Compute optimized | More CPU than memory | Batch processing, gaming servers, media transcoding, simulations |
| R, X | Memory optimized | More RAM than CPU | Databases, Redis/Memcached caches, big data, real-time analytics |

**The thinking behind the choice**

The real skill this video teaches is not memorising letters — it is asking one question before you launch anything: what does my application use most? If you do not know, start with a general purpose instance (T for testing, M for a real backend) and watch how it behaves. If the CPU is always at 100% while memory sits half empty, you need a C instance. If the memory is always full while the CPU is relaxed, you need an R instance. That observation step is formalised into a 5-step framework in Video 16.

### Real-Life Example

A small business in Lahore runs three things: a company website, a video conversion tool, and a customer database. One server type cannot serve all three well. The website gets steady visitors all day, so it runs on an M family instance — balanced and stable. The video conversion tool uses the CPU at 100% for hours, so it runs on a C family instance — more cores for the same money. The customer database holds everything in memory for fast searches, so it runs on an R family instance — lots of RAM. Each workload gets the family that matches what it uses most, and the business does not pay for resources it never touches. Meanwhile, the developer testing a new feature uses a cheap T family instance, because a test server does not need power — it needs to be cheap.

### Key Terms

- **Instance type:** The combination of family, generation, and size that defines an instance's CPU, memory, storage, and network.
- **Instance family:** The letter at the start of the type name (T, M, C, R, and others) that tells you what the instance is optimised for.
- **Generation:** The number after the family letter (for example, 3 in t3) — a newer generation means newer hardware.
- **General purpose:** Instances with a balanced mix of CPU, memory, and networking (T and M families).
- **Compute optimized:** Instances with more CPU power than memory (C family).
- **Memory optimized:** Instances with more RAM than CPU (R and X families).
- **Workload:** The application and the work it does on a server.
- **Bottleneck:** The resource that runs out first and slows everything down — usually CPU, memory, or disk.

### Remember / Exam Point

- Instance name format: family + generation + "." + size (for example, t3.micro — T family, 3rd generation, micro size).
- Size order: nano < micro < small < medium < large < xlarge < 2xlarge (and larger).
- T family = cheapest, best for dev/test. M family = balanced, best for stable web/mobile backends.
- C family = compute optimized (more CPU than memory). R and X families = memory optimized (more RAM than CPU).
- Always match the family to what your application uses most — CPU, memory, or a balance of both.

---

## 16. EC2 Instance Types and Selection Part II
**Duration:** 00:07:00 | **Video:** https://www.youtube.com/watch?v=vPvNZ37IKyw

### Definition

This video completes the EC2 instance families — storage optimized and accelerated computing — and then gives a 5-step framework for choosing the right instance type for any workload. The framework matters more than the list: AWS keeps adding new instance types, so the skill that lasts is knowing how to pick, test, and adjust, not memorising every family letter.

### In Detail

**Recap of Part I**

Three main categories were covered in Video 15: general purpose (M and T families), compute optimized (C family), and memory optimized (R and X families). This video adds the last two categories and then puts everything together into a method you can use for any project.

**Storage optimized — I, D, and H families**

Use these when your application needs very high disk throughput — high input/output to the disk. Some applications do not need much CPU or RAM; they need to read and write data to disk constantly and quickly. Practical examples: NoSQL databases like Cassandra or MongoDB, data warehousing like Hadoop, and applications like Elasticsearch. The rule is simple: when your application needs high disk I/O, use storage optimized. These instances come with fast local SSD storage attached, so reading and writing thousands of records per second does not slow down. A normal general purpose instance with ordinary disk would become the bottleneck for such a workload — the CPU would sit idle, waiting for the disk.

**Accelerated computing — P and G families**

These are mostly GPU-powered instances. A GPU (Graphics Processing Unit) is a special processor that can do thousands of small calculations at the same time, which makes it ideal for machine learning, graphics, and video work. Remember, a normal EC2 instance does **not** have a GPU attached — only a few families like P and G have a GPU. Use them for machine learning training, deep learning, 3D rendering, or video encoding. For most standard workloads, GPU instances are not required — a website or a database gains nothing from a GPU, and GPU instances are expensive, so using one for a normal website is a waste of money.

**The complete family map**

| Category | Families | What it gives most | Best for |
|---|---|---|---|
| General purpose | T, M | Balanced CPU, memory, network | Dev/test (T), stable web and mobile backends (M) |
| Compute optimized | C | More CPU than memory | Batch processing, gaming servers, media transcoding, simulations |
| Memory optimized | R, X | More RAM than CPU | Databases, Redis/Memcached, big data, real-time analytics |
| Storage optimized | I, D, H | Very high disk throughput (IOPS) | Cassandra, MongoDB, Hadoop, Elasticsearch |
| Accelerated computing | P, G | GPU power | ML training, deep learning, 3D rendering, video encoding |

There is also an **HPC optimized** category (High Performance Computing) for scientific workloads, which you can explore on your own. AWS keeps adding new instance types, so the list above is a snapshot at the time of recording — always check the AWS instance types page for the latest list.

**The 5-step selection framework**

1. **Identify the bottleneck** — find out what your application needs most. Does it use the most CPU? The most RAM? The most disk? Or does it use everything in a balanced way?
   - High CPU usage → compute optimized (C family).
   - High RAM usage → memory optimized (R/X families).
   - High disk or IOPS → storage optimized (I/D/H families).
   - Balanced usage → general purpose (M and T families).
   - GPU work (ML training, rendering) → accelerated computing (P/G families).
2. **Pick the first instance** based on step 1. This is a starting guess, not a final decision.
3. **Start small and monitor** — the first choice is not always the best choice, so monitor the instance you picked, especially if your project is important. Observe the logs and stats it generates — how much CPU and memory it is using. You can use Amazon Q to look at EC2 logs and overall working. From these stats you can find the right-sized instance, whether you need a larger or a smaller one. Monitoring tells you the truth that guessing cannot.
4. **Check on-demand pricing** of the instance you are considering before committing to it. Know the hourly cost before you launch, and multiply it by the hours you will run it. A small instance left running all month costs far less than a large one — but both are easy to misjudge if you never check the price.
5. **Consider Reserved Instances** for long-term use — they are better for the long term and are covered in the next lectures. For short-term needs, use Spot or On-Demand instead. Do not commit to a one-year or three-year reservation for an instance type you have not tested yet.

**Real-world examples**

Web services → T or M series. Databases → memory optimized. Log-heavy or disk-heavy applications like Elasticsearch or Hadoop → storage optimized. Machine learning training → P or G series. The pattern is always the same: name the bottleneck, then pick the family that feeds it.

**Checking instance details in the console**

You do not need to memorise every instance type, because the console shows you all of them. In the EC2 console, under "Instances" in the left bar, there is an "Instance Types" option. Click it to see all instance types. You can filter by free tier — for example t3.small, t4g.small, and t3.micro are in the free tier. For each type you can see how many vCPUs it has, its architecture (x86_64 or arm64), how much memory it has, how much storage is attached and whether it is SSD or HDD, and its network performance in gigabits. This page is the fastest way to compare types side by side before you launch. The AWS instance types page on the AWS website gives the same information with full details and the newest types.

### Real-Life Example

A student is asked to choose an instance for a university project: a search engine for old exam papers, built on Elasticsearch. He follows the framework. Step 1: the bottleneck is disk — Elasticsearch reads and writes index files constantly, so he needs high disk throughput, not extra CPU or RAM. That points to storage optimized (I family). Step 2: he picks an I family instance as his first choice. Step 3: he starts with a small one and watches CloudWatch — CPU stays low, memory stays comfortable, but disk I/O is high, which confirms the choice. Step 4: he checks the on-demand price before launching a bigger size. Step 5: the project runs for one semester only, so he does not buy a Reserved Instance — On-Demand is the right call. He picked the right family in five minutes, and the monitoring proved him right instead of him guessing.

### Key Terms

- **Storage optimized:** Instances built for very high disk read/write speed (I, D, H families).
- **Accelerated computing:** GPU-powered instances for machine learning, rendering, and video encoding (P and G families).
- **GPU (Graphics Processing Unit):** A processor that does thousands of small calculations at once — ideal for ML training and graphics.
- **IOPS:** Input/Output Operations Per Second — how many disk read/write operations a storage device can do each second.
- **HPC (High Performance Computing):** Very powerful computing for scientific and engineering workloads.
- **On-Demand pricing:** The pay-as-you-go hourly price of an instance, with no commitment.
- **Reserved Instances:** A pricing option where you commit for 1 or 3 years in exchange for a large discount (covered in Videos 17–18).
- **x86_64 / arm64:** Two processor architectures. Most traditional software runs on x86_64; arm64 (such as AWS Graviton) is newer and often cheaper for the same performance.

### Remember / Exam Point

- Storage optimized = I, D, H families — for high disk throughput (Cassandra, MongoDB, Hadoop, Elasticsearch).
- Accelerated computing = P and G families — GPU instances for ML training, deep learning, 3D rendering, video encoding.
- Most normal EC2 instances have no GPU.
- Selection framework: identify the bottleneck → pick a first instance → start small and monitor → check on-demand price → consider Reserved for long-term use.
- In the console, EC2 → Instance Types lets you compare vCPUs, architecture, memory, storage type, and network performance, and filter by free tier.
- AWS also has an HPC optimized category, and new instance types are added over time — check the AWS instance types page for the latest list.

---

## 17. EC2 Pricing Models Part I
**Duration:** 00:05:48 | **Video:** https://www.youtube.com/watch?v=zK0bWpuD33I

### Definition

An EC2 pricing model is the way you pay for an EC2 instance. AWS offers four models — On-Demand, Reserved Instances, Spot Instances, and Savings Plans — and the model you choose can change your bill by up to 90%. This video covers the first three. The rule is simple: match the pricing model to how steady and how interruptible your workload is. A server that runs all year should not be paid for by the hour, and a job that can be interrupted should not be paid for at full price.

### In Detail

EC2 charges per second or per hour. If you choose the right pricing model, you can save a lot of cost. If you choose the wrong one, you can face a lot of loss. So this is not a small detail — for a company running dozens of servers, the pricing model is often the difference between a manageable bill and a painful one. This video explains three models; Savings Plans are covered in Video 18.

**1. On-Demand Instances**

No long-term commitment. You are charged per second (with a minimum of 60 seconds) and the rate is shown per hour when you select an instance. You launch a server, use it for as long as you need, and delete it when you are done. There is no contract, no upfront payment, and no penalty for stopping early.

The analogy used in the video: it is like a taxi with no contract — when you need it, you call it, pay for the distance you travel, and close it. You would not sign a one-year taxi contract for a single trip across town, and you would not buy a car for one day of travel.

Best for: development, testing, unpredictable loads, and new projects. When you do not know how long a workload will run, or whether it will run at all next month, On-Demand is the safe choice. It is the most expensive per hour, but you only pay for the hours you actually use, and you can stop at any time.

**2. Reserved Instances (RIs)**

You can save **up to 72%** compared to On-Demand. For workloads you are 100% sure will always run on EC2, you make a contract with AWS in advance for **1 year or 3 years**. You pay upfront (or partly upfront, or monthly under the contract), and in return AWS gives you a large discount.

The analogy: a gym membership. If you know you will go to the gym for the next 6 or 12 months, you make a contract in advance, pay in advance, and get a big discount. In the same way, you pay upfront in AWS and get savings. The discount is AWS's reward for your commitment — because you promise to use the capacity, AWS can plan for it and charge you less.

Two types of Reserved Instance plans:

- **Standard:** You select one instance type and you use only that instance in your reservation. Discount is about **72%**. This is the maximum saving, because you give AWS the maximum certainty — one exact instance type, for one or three years.
- **Convertible:** If your workloads are a little unpredictable and you are not sure which instance type is best, you can change the family, operating system, or type of the instance. Discount is about **54%** — less than Standard, because you get flexibility. You pay for the freedom to change your mind.

These discount numbers can change over time, so always check the updated values on AWS before you commit.

Best for: workloads that run 24x7, all year long. A company website, a production database, a backend server that never sleeps — these are Reserved Instance workloads. If a server will run every hour of the year anyway, paying the On-Demand price for it is simply wasting money.

**3. Spot Instances**

You can save **up to 90%** of the cost — the biggest discount AWS offers. The analogy: a standby airline ticket — it can be very cheap, but you may or may not get it.

How it works: AWS data centers always have some spare capacity — servers that nobody is using right now. AWS sells that spare capacity very cheaply as Spot Instances. But AWS can take those instances back from you at any time, when a paying On-Demand customer needs the capacity. You get a warning of only **2 minutes** before AWS terminates your instance. Your work is interrupted, and you cannot stop it — the instance is simply gone.

Best for: batch jobs, big data, or fault-tolerant workloads — workloads where it does not matter for your business if they are terminated and run again. For example, converting a thousand video files: if the instance is taken away halfway, you lose some progress, but you can start the job again later and nothing important is lost. The same applies to data analysis jobs and rendering work.

**Never** run databases or production-heavy systems on Spot Instances, because if such workloads are deleted, your business can suffer a big loss. A database that disappears without warning takes your data and your customers with it. A production website that vanishes for even a few minutes loses sales and trust. Spot is for work that can be interrupted — never for work that must stay up.

**Summary table**

| Pricing model | Commitment | Saving vs On-Demand | Can it be interrupted? | Best for |
|---|---|---|---|---|
| On-Demand | None — pay per second/hour | 0% (the baseline price) | No | Dev/test, unpredictable loads, new projects |
| Reserved — Standard | 1 or 3 years, fixed instance type | Up to ~72% | No | Steady workloads running 24x7 all year |
| Reserved — Convertible | 1 or 3 years, can change type/family/OS | Up to ~54% | No | Steady workloads where the best type is uncertain |
| Spot | None — use spare capacity | Up to ~90% | Yes, with only a 2-minute warning | Batch jobs, big data, fault-tolerant work |

**Overall rule**

Start with On-Demand. If you have predictable, long-term workloads, move to Reserved Instances. If you have fault-tolerant or batch workloads where termination and re-running causes no loss to your business, use Spot Instances. Do not commit to a reservation before you have run the workload on On-Demand and confirmed the instance type is right — that is the right-sizing lesson from Video 16, and it applies here too.

### Real-Life Example

A small media company in Karachi converts wedding videos for clients. The conversion work is done in batches overnight, and if a job is interrupted, it can simply be restarted — no customer is waiting live. They run the conversion jobs on Spot Instances and pay up to 90% less than the On-Demand price. Meanwhile, their company website, which must stay online 24x7 all year, runs on a Reserved Instance with a 1-year commitment, saving about 72%. And when a developer tests a new feature, she launches an On-Demand instance for two hours and deletes it. Three workloads, three pricing models — each one matched to how steady and how interruptible the work is. If they had run everything on On-Demand, their bill would be several times higher; if they had run the website on Spot, it would have gone offline without warning.

### Key Terms

- **On-Demand Instances:** EC2 instances with no commitment, charged per second (minimum 60 seconds) at the hourly rate.
- **Reserved Instances (RIs):** A 1-year or 3-year commitment to use an instance type, in exchange for a large discount (up to ~72%).
- **Standard RI:** A Reserved Instance locked to one instance type — maximum discount (~72%), no flexibility.
- **Convertible RI:** A Reserved Instance that lets you change the family, OS, or type — lower discount (~54%), more flexibility.
- **Spot Instances:** Very cheap instances using AWS spare capacity (up to ~90% saving), which AWS can take back with a 2-minute warning.
- **Fault-tolerant workload:** Work that can be interrupted and restarted without harming the business.
- **Upfront payment:** Money paid in advance at the start of a Reserved Instance contract.

### Remember / Exam Point

- On-Demand = no commitment, pay per second/hour — best for dev/test, unpredictable loads, new projects.
- Reserved Instances = 1-year or 3-year commitment, up to 72% saving — best for steady 24x7 workloads.
- Standard RI ≈ 72% discount, fixed instance type. Convertible RI ≈ 54% discount, can change family/OS/type.
- Spot Instances = up to 90% saving, but AWS can terminate them with only a 2-minute warning.
- Never run databases or production systems on Spot Instances.
- Discount percentages change over time — always check the current values on AWS.

---

## 18. EC2 Pricing Models Part II
**Duration:** 00:07:34 | **Video:** https://www.youtube.com/watch?v=wWN3BzZwRjs

### Definition

Savings Plans are the fourth EC2 pricing model. Unlike Reserved Instances, they do not lock you to one instance type. Instead, you commit to a fixed hourly spend — for example, $X per hour — for 1 year or 3 years, and in return you get a large discount of around 66% to 72%. This video explains Savings Plans, shows how to combine all four pricing models for different workloads, gives a real cost comparison, and ends with five cost-optimization strategies.

### In Detail

**Savings Plans — the flexible commitment**

Savings Plans are the last pricing model. The key difference from Reserved Instances is flexibility. With a Reserved Instance, the instance type you select cannot be changed — you reserved a specific type, and that is what you get. A Savings Plan applies across instance types, so you are not locked to one type. If your application grows and you move from a medium instance to a large one, the Savings Plan discount follows you.

How Savings Plans work: you commit to a fixed hourly spend (for example, $X per hour) for 1 year or 3 years, and in return you get a large discount — around 66% to 72%. You are not committing to a server; you are committing to a level of spending. As long as you use at least that much compute per hour, the discount applies.

**Two types of Savings Plans**

- **Compute Savings Plans:** You can use any EC2 instance, Fargate, or Lambda, in any region, any family, and any size. Discount is about **66%**. This is the most flexible option — it covers almost any compute usage you have, anywhere. It is the right choice when your workloads are still changing and you do not want to be tied to one region or family.
- **EC2 Instance Savings Plans:** You commit to a single region and a single instance family, but you get flexible sizes and flexible operating system options. Discount is about **72%**. This is the higher discount, and you pay for it with a narrower commitment: one region, one family — but within that family, you can change sizes and operating systems freely.

These numbers are as given in the recording and may be updated in future, so always check the current figures on AWS.

**Reserved Instances vs Savings Plans — the one-line difference**

A Reserved Instance locks you to an instance type. A Savings Plan locks you to an hourly spend. If you are sure about the exact instance type and it will not change, a Standard Reserved Instance gives you the top discount. If you want the discount but your instance types may change, a Savings Plan is the better choice.

**Combining the pricing models — which model for which workload**

A real account does not use one pricing model for everything. It uses all four, each for the workload it suits:

- A web server that runs 24x7, 7 days a week, 365 days a year → **Reserved Instances**. It never stops, so the commitment is safe and the saving is large.
- Batch jobs that can be interrupted without any loss to the business → **Spot Instances**. They are the cheapest, and interruption does not hurt.
- Instances needed only during business hours for development or testing → **On-Demand**. Delete them after business hours and create them again before business hours start. Paying for a test server at 3 a.m. when nobody is using it is pure waste.
- A new business whose workloads are still starting out and are expected to grow → **Compute Savings Plan**, because it stays flexible as workloads evolve. The business gets a discount without being locked to instance types it may outgrow.

**Cost comparison example (m5.large, as per the recording)**

The video compares the yearly cost of one m5.large instance under each model:

| Pricing model | Cost per year | Saving vs On-Demand |
|---|---|---|
| On-Demand | about $841 | — (baseline) |
| Reserved, 1 year | about $496 | almost 41% saving |
| Reserved, 3 years, all upfront | about $310 | about 63% saving |
| Spot | about $263 | about 69% saving, but Spot instances can be interrupted at any time |

Read this table carefully: a 3-year Reserved Instance costs little more than a Spot Instance, but it can never be taken away from you. And a 1-year reservation already saves 41%. The lesson is that the cheapest option is not always the best option — reliability has a value, and the table lets you put a price on it. These figures are from the recording; prices change over time, so check the current pricing on AWS.

**The complete pricing comparison**

| Pricing model | Commitment | Discount | Can it be interrupted? | Best for |
|---|---|---|---|---|
| On-Demand | None | 0% | No | Dev/test, unpredictable loads, new projects |
| Reserved (Standard) | 1 or 3 years, fixed type | Up to ~72% | No | Steady 24x7 workloads |
| Reserved (Convertible) | 1 or 3 years, flexible type | Up to ~54% | No | Steady workloads, uncertain type |
| Spot | None (spare capacity) | Up to ~90% | Yes — 2-minute warning | Batch jobs, fault-tolerant work |
| Savings Plan — Compute | 1 or 3 years, fixed $/hour | ~66% | No | Growing workloads, any EC2/Fargate/Lambda, any region/family/size |
| Savings Plan — EC2 Instance | 1 or 3 years, fixed $/hour | ~72% | No | One region, one family, flexible size and OS |

**Five cost-optimization strategies**

1. **Right-size before committing:** Always monitor the instance you selected first. Only when you are 100% sure the instance is the right fit should you reserve it or buy a Savings Plan for it, so you actually get the savings. Committing to the wrong size locks in waste for one or three years.
2. **Use AWS Cost Explorer:** A very good service that gives you automated, data-driven recommendations on where you can reduce cost according to your usage, along with best practices. It looks at your real usage and tells you where money is leaking — far better than guessing.
3. **Stop unused instances:** A big problem in the industry is that people leave unused instances running. If you have development or test instances that are only used in business hours, stop or delete them after hours and create them again the next day. For example, if your business day is 10 hours, the instance runs for 10 hours and is off for the remaining 14 hours — a huge saving. A server running all month costs about 2.4 times more than the same server running only during a 10-hour business day.
4. **Auto Scaling and Spot Instances:** When you have a good application or website, use Auto Scaling. With less traffic, use fewer instances; when traffic increases — for example during a sale — Auto Scaling increases the number of instances. Auto Scaling is covered in detail in upcoming lectures. You can also add Spot Instances into Auto Scaling for workloads that can be interrupted without business loss, so your extra capacity during a traffic spike costs almost nothing.
5. **Quarterly pricing reviews:** Even when you have the best-suited instance, always do quarterly, half-yearly, or annual cost reviews, and check whether AWS has new recommendations that can reduce your cost further. Prices change, new instance types appear, and a workload that was right six months ago may be over-provisioned today. Cost optimization is a habit, not a one-time task.

### Real-Life Example

Daraz runs a big sale, and its traffic jumps many times over for a few days. It cannot pay On-Demand prices for all the extra servers it needs during the sale — the bill would be enormous — and it cannot put its main website on Spot Instances, because the website must never disappear. So it combines the models. The core website servers, which run all year, are on Reserved Instances. The extra servers that handle the sale traffic are added by Auto Scaling, and many of them are Spot Instances — cheap, and if one is taken away, Auto Scaling simply launches another one, because the work is fault-tolerant. The developers' test servers run on On-Demand and are deleted every evening. And the company's overall compute spend is covered by a Compute Savings Plan, which gives a discount across all of it. One company, four pricing models, each doing the job it is best at — and that is how a cloud bill stays under control.

### Key Terms

- **Savings Plans:** A pricing model where you commit to a fixed hourly spend for 1 or 3 years and get a discount of around 66% to 72%, without being locked to an instance type.
- **Compute Savings Plans:** The flexible type — any EC2, Fargate, or Lambda, any region, family, or size, about 66% discount.
- **EC2 Instance Savings Plans:** One region and one family, flexible size and OS, about 72% discount.
- **Cost Explorer:** An AWS service that analyses your usage and gives data-driven recommendations to reduce cost.
- **Auto Scaling:** An AWS feature that automatically adds instances when traffic rises and removes them when traffic falls.
- **Right-sizing:** Choosing the instance size that matches what your workload actually uses — not too big, not too small.
- **All upfront:** Paying the full Reserved Instance price at the start of the contract, which gives the biggest discount.

### Remember / Exam Point

- Four pricing models in total: On-Demand, Reserved Instances, Spot Instances, Savings Plans.
- Savings Plans commit to an hourly spend for 1 or 3 years, not to a specific instance type.
- Compute Savings Plans ≈ 66% discount (any EC2/Fargate/Lambda, any region, family, size). EC2 Instance Savings Plans ≈ 72% discount (one region, one family, flexible size and OS).
- Cost example (m5.large per year): On-Demand $841, Reserved 1-year $496 (41% saving), Reserved 3-year $310 (63% saving), Spot $263 (69% saving, but interruptible).
- Always right-size and monitor first, then commit — never reserve an instance you have not tested.
- Use Cost Explorer for data-driven cost recommendations.
- Stop or delete unused instances after business hours; use Auto Scaling with Spot for interruptible workloads.
- Do a cost review every quarter (or at least twice a year).

---

# Week 1 — Cloud Computing (Expanded Notes, Part C: Videos 19–27)

**Course:** Cloud Computing (CLC403), DigiSkills DSTP 3.0 Batch 05
**Instructor:** Abdul Hadi
**Note:** These are expanded notes for videos 19–27 of Week 1. Each section follows the video closely, with extra explanation of the terms the video mentions briefly. Simple, easy English throughout.

---

## 19. Security Groups and Network Access Part I

**Duration:** 00:07:54 | **Video:** https://www.youtube.com/watch?v=cRndOfIEkh0

### Definition

A **security group** is a virtual firewall for EC2 instances. It controls which traffic can come into your instance (inbound traffic) and which traffic can go out of your instance (outbound traffic). Just like the firewall on your own laptop decides which connections are allowed, a security group decides which connections are allowed to reach your EC2 instance.

A **firewall** is a guard at the door of a computer or a network. It looks at every piece of traffic that tries to enter or leave, and it allows or blocks it based on the rules you set. Every computer already has a basic firewall built in — Windows, macOS, and Linux all have one. In AWS, the security group is the firewall for your EC2 instances, and you control it from the AWS Console.

### In Detail

#### Inbound and outbound rules

Traffic moves in two directions, and a security group controls both:

- **Inbound rules** control traffic coming from an external network into your instance. For example, when a person opens your website in a browser, that request is inbound traffic. When you connect to your instance with SSH, that is also inbound traffic.
- **Outbound rules** control traffic going from your instance out to an external network. For example, when your instance downloads a software update from the internet, or when your web server sends a page back to a visitor's browser, that is outbound traffic.

Every inbound rule has three main parts:

1. **Protocol** — the type of traffic. The three main protocols are TCP, UDP, and ICMP. (These are explained in detail in video 20.)
2. **Port** — the specific "door" through which traffic is allowed. A server has thousands of ports, but only a few are commonly used. The important ones to remember are:

   | Port | Service |
   |------|---------|
   | 80 | HTTP (normal website traffic) |
   | 443 | HTTPS (secure website traffic) |
   | 22 | SSH (remote login to a Linux server) |
   | 3306 | MySQL (database) |
   | 3389 | RDP (remote login to a Windows server) |

3. **Source** — where the traffic comes from. This is usually an IP address or a range of IP addresses. The source `0.0.0.0/0` means "anywhere" — any computer on the internet.

#### The default behaviour

When you create an EC2 instance, AWS sets up the security group with two defaults:

- **All inbound traffic is denied.** Nothing can come in unless you allow it. This is a safe starting point — your instance is closed to the world until you decide to open a door.
- **All outbound traffic is allowed.** Your instance can reach out to the internet freely, for example to download updates or to send replies to visitors.

You can change the outbound default if you want. Some companies do this on purpose: they set outbound to "deny all" and then open only the ports they need, one by one. Why would a company do that? Because they do not want their data to leave the network. For example, a bank or a hospital may block all outgoing traffic except the few connections its systems really need. That way, even if someone gets inside, they cannot easily send data out.

#### Which source to use for which service

A web server is meant to be open to everyone, so its HTTP (port 80) and HTTPS (port 443) rules use the source `0.0.0.0/0` — anyone in the world can visit the website. SSH (port 22) is different. SSH gives full control of the server, so it should only be open to your own computer. Opening SSH to `0.0.0.0/0` means anyone on the internet can try to log in to your server, and automated programs scan the whole internet looking for open SSH ports all day long. In a real setup, never open SSH to everyone — allow only your own IP address. (In the video the instructor uses "Anywhere" for SSH just as a quick example, but he makes it clear this is not the right choice for a real server.)

#### Creating a security group in the console

The video shows the steps in the AWS Console:

1. Go to **EC2 → Security Groups** in the left menu (or search "Security Groups").
2. Click **Create security group** in the top-right corner.
3. Give it a useful name. The instructor names his example **"SSH Inbound Security Group"** because it will open port 22 for SSH.
4. Add a description so that anyone who sees the group later knows what it is for.
5. Select the **VPC**. AWS creates a default VPC for every new account, so for now you select the default VPC.
6. Add an **inbound rule**. Click **Add rule**. For a standard service, pick it from the list — SSH, HTTP, HTTPS — and the protocol and port are filled in automatically. SSH is TCP, port 22. For your own application that runs on a custom port, choose **Custom TCP** and type in your own port number or port range.
7. Set the **source**. For the example, the instructor uses Anywhere IPv4 (`0.0.0.0/0`).
8. You can add a **description** to each rule, for example which server it connects to. This is good practice — a month later, you will not remember why a rule exists unless you wrote it down.
9. Add **tags**. The instructor adds a tag with key `Environment` and value `Dev`. Tags help you organise resources properly in a professional environment. When a company has hundreds of security groups, tags are how you tell which ones belong to development, testing, or production.
10. Click **Create security group**.

You do not need to add outbound rules here, because security groups are **stateful** — a feature explained in the next video. In short, stateful means the security group remembers allowed traffic and lets the reply go back out automatically.

### Real-Life Example

Think of a small shop in Faisalabad that puts its price list on a website hosted on EC2. The website must be open to everyone, so the security group allows HTTP (port 80) and HTTPS (port 443) from `0.0.0.0/0` — any customer in Pakistan or anywhere else can open the site. But the shop owner is the only person who should log in to the server, so SSH (port 22) is open only to the owner's own home IP address. If a stranger on the internet tries SSH, the security group simply drops the connection — the door is closed to them, but wide open for customers visiting the website.

### Key Terms

- **Security group** — a virtual firewall for EC2 instances that controls inbound and outbound traffic.
- **Firewall** — a guard that allows or blocks traffic based on rules.
- **Inbound rule** — a rule for traffic coming into the instance from outside.
- **Outbound rule** — a rule for traffic going out of the instance to outside.
- **Protocol** — the type of traffic, mainly TCP, UDP, or ICMP.
- **Port** — a numbered "door" on a server; HTTP 80, HTTPS 443, SSH 22, MySQL 3306, RDP 3389.
- **Source** — where the traffic comes from, an IP address, a range, or `0.0.0.0/0` (anywhere).
- **VPC** — Virtual Private Cloud, your own private network inside AWS.
- **Tag** — a key-value label (for example `Environment = Dev`) used to organise AWS resources.

### Remember / Exam Point

- Security group = virtual firewall for EC2; it controls inbound and outbound traffic.
- Default inbound = deny all; default outbound = allow all.
- An inbound rule has three parts: protocol + port + source.
- HTTP = 80, HTTPS = 443, SSH = 22, MySQL = 3306, RDP = 3389.
- Never open SSH (port 22) to `0.0.0.0/0` in a real setup — allow only your own IP.
- Use meaningful names, descriptions, and tags for your security groups so they stay clear later.
- Security groups are stateful — the next video explains what that means.

---

## 20. Security Groups and Network Access Part II

**Duration:** 00:07:38 | **Video:** https://www.youtube.com/watch?v=xLdiF7DwzF0

### Definition

This video explains the most important feature of security groups: **stateful behaviour**. Stateful means the security group remembers the traffic you allowed. When a request comes in through an inbound rule, the reply is allowed to go back out automatically — you do not need to add a matching outbound rule. It works the other way too: if you allow an outbound rule, the matching inbound reply is automatically allowed.

It also explains the three main protocols (TCP, UDP, ICMP), port ranges, using another security group as a source, and the best practices for writing security group rules.

### In Detail

#### Stateful behaviour — the security group remembers

Imagine you open inbound port 80 (HTTP) so people can visit your web server. A visitor's browser sends a request to your server. Your server must send the web page back — that reply is outbound traffic. With a stateful firewall, you do **not** need to open outbound port 80 as well. The security group remembers: "this reply belongs to a request I already allowed in on port 80 from that same source, so I will let it out." The return traffic is automatically permitted.

The same works in reverse. If you add an outbound rule — for example, your instance is allowed to reach out to the internet to download updates — the reply coming back in is automatically allowed. You never need to write the same rule twice, once for each direction.

This saves you from adding duplicate rules, and it also makes your setup safer: fewer rules mean fewer chances to open something by mistake. This is the key difference between a security group and a **Network ACL (NACL)**. A NACL is the other firewall in AWS, and it is **stateless** — it does not remember anything, so with a NACL you must write both the inbound rule and the matching outbound rule yourself. The video only mentions this in passing, but the comparison is worth remembering:

| Feature | Security Group | Network ACL (NACL) |
|---------|---------------|-------------------|
| Type | Stateful — remembers allowed traffic | Stateless — remembers nothing |
| Return traffic | Allowed automatically | Needs its own rule in the other direction |
| Level | Attached to an instance (its network interface) | Attached to a whole subnet |
| Default | Deny all inbound, allow all outbound | Allow all inbound and outbound |

Security groups are where you do your everyday firewall work; NACLs are covered in more detail later in the course.

#### The three protocols

| Protocol | Full name | When to use it | Examples |
|----------|-----------|----------------|----------|
| TCP | Transmission Control Protocol | When traffic must reach its destination reliably and in the right order | HTTP, HTTPS, SSH |
| UDP | User Datagram Protocol | When you need a fast connection and can accept losing some packets | Live video streaming, peer-to-peer gaming |
| ICMP | Internet Control Message Protocol | Only to test the connection between network devices, or to share error messages | ping |

Think of TCP like a registered letter: the post office checks that it arrived, and if a page is missing, it sends it again. That is why websites and logins use TCP — nothing may be lost. UDP is like shouting across a room: it is fast, but if someone misses a word, nobody repeats it. That is fine for a live video stream, where a lost frame just means a tiny glitch, not a broken page. ICMP is like knocking on a door to check if someone is home — the `ping` command sends an ICMP message and waits for a reply, just to test whether the other computer is reachable.

#### Ports: single, range, or all

In a rule you can allow:

- **A single port** — for example, port 22 for SSH.
- **A port range** — for example, ports 8000–9000, if your application uses many ports.
- **All ports** — every port. This is rarely a good idea, and you should only do it when you really need it, for a short time, in a test environment.

#### Source and destination: a security group as a source

The source of a rule does not have to be an IP address. It can be:

- A single IP address (for example, your own computer).
- A whole network, written as a CIDR block (for example, `10.0.0.0/16`).
- **Another security group.** Instead of writing an IP, you add the other security group's ID as the source.

This last option is very useful. Suppose you have backend servers that talk to a database server. In the database's security group, you allow MySQL (port 3306) from the backend's security group. Now every server in the backend security group is allowed to reach the database — no matter how many backend servers there are, and no matter what their IP addresses are. When you add a new backend server, it is allowed automatically, because it carries the same security group. You never have to list IP addresses one by one, and you never have to update the database rule when a backend server's IP changes.

#### Best practices

1. **Least privilege** — open only the ports and protocols you actually need. If you need only SSH, open only port 22. If you need only HTTP, open only port 80. Every open port is a door someone could try.
2. **Meaningful names** — give security groups names that explain their purpose, for example "Web Server Public" or "Database Private". When a team has dozens of groups, a clear name saves everyone time and prevents mistakes.
3. **Think before you change** — before you add or delete a security group, think about the other security groups and connections linked to it. Deleting a group can break connections that depended on it. Creating a new group with wide rules can allow extra traffic that harms your server or your network.

#### Troubleshooting checklist

Two problems come up again and again, and both are usually a security group rule:

- **Website not loading?** Check the inbound rules for TCP ports 80 and 443. Websites usually allow source `0.0.0.0/0` (anywhere, no restriction). If port 80 is missing, the browser cannot reach the web server at all.
- **Cannot SSH into your server?** Check that port 22 is allowed as an inbound rule in its security group, and check that the source includes your IP address.

### Real-Life Example

A student in Lahore runs a small online shop: a web server in front, and a database server behind it. The web server's security group, "Web Server Public", allows HTTP (80) and HTTPS (443) from anywhere, and SSH (22) only from the student's laptop. The database server's security group, "Database Private", allows MySQL (3306) only from the web server's security group — not from any IP address at all. A hacker on the internet cannot reach the database directly, because the database group has no rule that allows them. When the student adds a second web server to handle more customers, it gets the same "Web Server Public" group, and it can reach the database immediately — no new rule needed. That is the power of using a security group as a source.

### Key Terms

- **Stateful** — the firewall remembers allowed traffic, so return traffic is automatically permitted.
- **Stateless** — the firewall remembers nothing; every direction needs its own rule (this is how a NACL works).
- **TCP** — reliable, in-order protocol; used by HTTP, HTTPS, and SSH.
- **UDP** — fast protocol that can lose some packets; used by live streaming and gaming.
- **ICMP** — protocol for testing connections and sharing error messages; used by ping.
- **Port range** — a set of ports allowed in one rule, for example 8000–9000.
- **CIDR block** — a way of writing a range of IP addresses, for example `10.0.0.0/16`.
- **Least privilege** — the rule of opening only what you need, nothing extra.
- **NACL (Network Access Control List)** — the subnet-level firewall in AWS; stateless, unlike a security group.

### Remember / Exam Point

- Security groups are stateful — an inbound rule automatically allows the matching outbound reply, and vice versa.
- TCP = reliable and in order (HTTP, HTTPS, SSH); UDP = fast, some loss is okay (streaming, gaming); ICMP = connection testing and errors (ping).
- A security group itself can be used as a source — best for backend-to-database traffic.
- Least privilege: open only what you need, nothing extra.
- Meaningful names like "Web Server Public" and "Database Private" save confusion later.
- Website down? Check ports 80/443 inbound. SSH failing? Check port 22 inbound.
- Security group = stateful, instance-level. NACL = stateless, subnet-level.

---

## 21. Key Pairs and Instance Access

**Duration:** 00:16:15 | **Video:** https://www.youtube.com/watch?v=IuK8wF7yK8w

### Definition

A **key pair** is a pair of two related cryptographic keys: a **public key** and a **private key**. They work together like a lock and its key. The public key is the lock — you can share it with anyone, and it is stored on the server. The private key is the key that opens that lock — it stays with you, and keeping it safe is your responsibility.

EC2 uses key pairs instead of passwords to log in to instances. There is no password to guess, so a brute-force attack — where a program tries thousands of passwords one after another — simply cannot work. That makes key pairs much more secure than passwords.

### In Detail

#### How a key pair works

When you connect to an EC2 instance, your computer proves who you are using the private key, and the server checks that proof against the public key it holds. If they match, you are let in. Nobody can log in with the public key alone, because the public key is only the lock — it cannot open itself.

Think of it like the lock on your house door. You can show the lock to anyone; seeing it does not let them in. Only the person holding the matching key can open the door. In the same way, you can share your public key freely, but your private key must never leave your hands.

#### Key types and file formats

| Item | Options | Notes |
|------|---------|-------|
| Key type | **RSA** | The most widely used type in the industry. |
| Key type | **ED25519** | Newer, smaller, and more efficient than RSA. |
| File format | **.pem** | Used on Linux, macOS, and the AWS CLI. |
| File format | **.ppk** | Used on Windows with PuTTY. |

When you create a key pair, you choose the type and the format. RSA with `.pem` is the safe default choice for most students, because the course mostly uses the Linux terminal. If you work on Windows with PuTTY, you need `.ppk` — PuTTY does not understand `.pem` files.

#### Creating a key pair in the AWS Console

1. Go to **EC2 → Key Pairs** in the left sidebar (or search "Key Pairs").
2. Click **Create key pair**.
3. Give it a name — use something clear, for example `my-first-key`.
4. Choose the key type: **RSA**.
5. Choose the file format: **.pem** (or .ppk if you use PuTTY on Windows).
6. Click **Create**. The private key file downloads to your computer.

**The private key is downloaded only once.** AWS keeps the public key and gives you the private key one single time. If you lose the file, AWS cannot give it to you again — you will have to create a brand-new key pair. So save it carefully the moment it downloads.

#### Storing the private key safely

- Keep it in a secure folder on your laptop that only you can access.
- On Linux and macOS, set its permissions to `400` (read-only for the owner) with this command:

  ```bash
  chmod 400 my-key.pem
  ```

  SSH will refuse to use a private key file that is open to other users, so this step is not optional — it is required.
- Never upload a private key to a GitHub repository, never paste it into a chat, and never email it to yourself. A password manager is a good place to store a backup copy.

#### Connecting from Linux, macOS, or the AWS CLI

First set the permission, then connect with SSH using the `-i` option to point to your private key file:

```bash
chmod 400 my-key.pem
ssh -i my-key.pem ec2-user@54.123.45.67
```

(Replace `my-key.pem` with your key file name and `54.123.45.67` with your instance's public IP address.)

The **username depends on the operating system** of the AMI you chose:

| AMI / Operating system | Username |
|------------------------|----------|
| Amazon Linux | `ec2-user` |
| Ubuntu | `ubuntu` |
| Windows (RDP) | `Administrator` |

The username is shown under the AMI when you select it during launch, so always check it there.

On your **first connection**, SSH will ask you to confirm the host fingerprint — it shows a message asking whether you trust this server. Type `yes` and press Enter, and you will be connected. This check happens only the first time; after that, your computer remembers the server.

#### Connecting from Windows with PuTTY

If you use Windows, PuTTY is the classic tool for SSH:

1. Download PuTTY from **putty.org**.
2. Open PuTTY and enter the instance's **public IP** address.
3. Go to **Connection → Data** and enter the username (for example `ec2-user`).
4. Go to **Connection → SSH → Auth** and select your private key file.
5. Click Open to connect.

Remember: PuTTY only supports the `.ppk` format, not `.pem`. If you created a `.pem` key in AWS, you must convert it with PuTTYgen first, or create a `.ppk` key pair from the start.

#### Creating a key pair with PuTTYgen (on your own Windows machine)

PuTTYgen is a small program that comes with PuTTY. You can use it to create your own key pair:

1. Open PuTTYgen.
2. Keep the default type **RSA** and 2048 or 4096 bits.
3. Click **Generate** and move your mouse over the blank area — the mouse movement creates randomness that the program uses to make the key.
4. You can add an optional **passphrase** — a password that encrypts the private key, so even if someone steals the file, they cannot use it without the passphrase.
5. Save the public key, then save the private key. PuTTYgen saves the private key in `.ppk` format.
6. If you open the key files in Notepad, they look like random gibberish text — that is normal. A key is a long string of random-looking characters.

#### Public IP and Elastic IP

By default, every EC2 instance gets a public IP address automatically when it launches. But there is a catch: **if you stop the instance and start it again, that default public IP can change.** Your old IP may be given to someone else, and your instance gets a new one. That is a problem if your website address or your SSH shortcut points to the old IP.

An **Elastic IP** is a static public IP address that stays attached to your resource until you delete it. You can allocate one from **EC2 → Elastic IPs** and associate it with your instance. After that, the IP never changes — stop, start, reboot, it stays the same. Most of the time, for learning and practice, the automatic public IP is enough. You need an Elastic IP when something must always reach your server at the same address, for example a real website or an app that other systems connect to.

One billing note: an Elastic IP is free while it is attached to a running instance, but AWS charges for it when it is sitting unused. So do not allocate Elastic IPs and forget about them.

#### Connecting to a Windows instance with RDP

Linux instances use SSH, but Windows instances use **RDP (Remote Desktop Protocol)**:

1. Open the **Remote Desktop** app built into Windows.
2. Enter the instance's public IP address.
3. Use the username **`Administrator`**.
4. To get the password: go to the instance → **Actions → Security → Get Windows Password**, upload your private key file, and click **Decrypt Password**. Windows encrypts the password with the public key, so only your private key can decrypt it.
5. Copy the password, paste it into RDP, confirm the connection, and you are in — you will see the full Windows desktop of your server.

### Real-Life Example

A student in Faisalabad launches his first EC2 instance and downloads `saqlain-key.pem`. He puts the file in a folder called `aws-keys` on his laptop, runs `chmod 400 saqlain-key.pem`, and connects with `ssh -i saqlain-key.pem ec2-user@54.210.33.18`. It works. A week later he makes a mistake: he uploads his project folder to GitHub, and the `.pem` file is inside it. Now his private key is public on the internet. Anyone who finds it can try to log in to his server. The fix is to delete that key pair in AWS, create a new one, and launch with the new key — and this time, to keep the `.pem` file out of every Git repository. The lesson: a private key is like the key to your house. You would never tape it to your front door, and you should never put it in a public repository.

### Key Terms

- **Key pair** — a matching public key and private key used to log in without a password.
- **Public key** — the "lock", stored on the server, safe to share.
- **Private key** — the "key", kept only by you, downloaded once, never shared.
- **RSA** — the most widely used key type.
- **ED25519** — a newer, smaller, more efficient key type.
- **.pem** — key file format for Linux, macOS, and the AWS CLI.
- **.ppk** — key file format for PuTTY on Windows.
- **PuTTY** — a free SSH program for Windows.
- **PuTTYgen** — a tool that creates key pairs and converts key formats on Windows.
- **Passphrase** — an optional password that encrypts a private key.
- **Host fingerprint** — a check shown on your first SSH connection, to confirm the server is the one you expect.
- **Elastic IP** — a static public IP address that does not change when the instance stops and starts.
- **RDP (Remote Desktop Protocol)** — the way to connect to a Windows server's desktop.

### Remember / Exam Point

- Public key = lock (on the server, shareable); private key = key (with you only, keep it secret).
- No password is needed with a key pair — this removes password guessing attacks.
- RSA = most common; ED25519 = modern and efficient. `.pem` = Linux/macOS/CLI; `.ppk` = PuTTY on Windows.
- The private key downloads only once — lose it and you must make a new key pair.
- Linux/macOS: `chmod 400 key.pem`, then `ssh -i key.pem username@public-ip`.
- Amazon Linux username = `ec2-user`; Ubuntu username = `ubuntu`; Windows RDP username = `Administrator`.
- Never put a private key in a GitHub repo.
- A default public IP can change after stop/start; an Elastic IP stays the same.

---

## 22. EC2 Instance Lifecycle

**Duration:** 00:08:24 | **Video:** https://www.youtube.com/watch?v=MbHfy2cbl2M

### Definition

The **EC2 instance lifecycle** is the set of states an instance passes through from the moment you create it until you delete it. The main states are **pending**, **running**, **stopping**, **stopped**, **hibernate**, **reboot**, and **terminated**. Each state means something different for your data, for whether the instance is working, and for your bill.

### In Detail

#### The states, in order

**Pending (provisioning).** This is the state right after you create an instance. AWS is setting everything up: the operating system is starting, IP addresses are being attached, and all the parts are being connected. It takes a short time — usually under a minute. Once everything is ready and the OS has started, the instance moves to running.

**Running.** The instance is up and working. Your applications can serve traffic, and you can connect to it. From running, you can stop it, reboot it, hibernate it, or terminate it.

**Stopping → Stopped.** When you stop an instance, it first shows "stopping" while the operating system shuts down gracefully and all processes stop. Then it becomes "stopped". A stopped instance is like a computer that is switched off: nothing is running, but the machine still exists. You can start a stopped instance again later — it is the same instance, with the same data on its disks.

**Hibernate.** Hibernate is a special kind of stop. The difference is what happens to the **RAM** (the memory). In a normal stop, the RAM is completely cleared. In hibernate, the RAM data is saved to storage, so when you start the instance again, it continues exactly from where it left off — your programs are still open, your work is still there.

**Reboot.** Restarting the instance. It stays the same instance, keeps its data, and comes back up. It is the same as restarting your laptop.

**Terminated.** Permanent. When you terminate an instance, everything shuts down and the instance goes into the terminated state. You cannot restart it, reboot it, or stop it afterwards, and you cannot get the same instance, its data, or its IP addresses back. You must create a new instance.

#### Billing while stopped

This is one of the most important points in the video, because it directly affects your money:

- When an instance is **stopped**, you **stop paying for compute** (the CPU and memory). If an instance stays stopped for 2 hours, you pay no compute cost for those 2 hours.
- But you **keep paying for anything still attached to it**, such as **EBS storage volumes** and an **Elastic IP** address. Storage costs money whether the instance is running or not, because your data still sits on AWS disks.
- So "stopped" is not the same as "free". It is cheap, but not zero.

#### Public IP after stop and start

When you start a stopped instance again, its **public IP address may change** — unless you use an Elastic IP. This is the same point from video 21, and it matters here too: if you saved the old IP in a bookmark or a script, it may stop working after a stop/start. An Elastic IP stays the same.

#### Stop vs Hibernate — the RAM difference

| | Stop | Hibernate |
|---|---|---|
| What happens to RAM | Completely cleared; temporary data in memory is lost | Saved to storage, so it is kept |
| What happens to the OS | Shuts down fully | Not fully shut down — paused |
| On start | Fresh boot, like switching your laptop on | Resumes from where you left off, like opening the laptop lid |
| Best for | Saving money when you will not use the instance for a while | Pausing work in the middle and continuing later without losing anything |

The laptop comparison from the video is the easiest way to remember it: **stop = shutting down your laptop; hibernate = closing the laptop lid.** When you shut down, everything in memory is gone and the laptop boots fresh. When you close the lid, everything is exactly where you left it.

#### Hibernate must be enabled at launch

You cannot hibernate an instance directly unless you enabled the hibernate option **when you launched it**. In the launch screen, the hibernate option is off by default. If you try to hibernate an instance that was not configured for it, you get an error like: *"Failed to hibernate the instance — this instance can't be hibernated because it was not configured at launch."* The video shows this error happening in the console. So if you think you will need hibernate, turn it on at launch time — you cannot add it later. It is also worth knowing that hibernate is not needed every time; for most practice work, a normal stop is enough.

#### What termination deletes

- The **root volume** attached to the instance is deleted by default, unless you change that setting in the advanced settings ("Delete on termination"). In video 23 the instructor leaves this as Yes, so the storage goes away with the instance.
- **Additional EBS volumes** are deleted only if you chose that option for them.
- If the instance has **instance store storage**, it is deleted automatically, and its contents are always lost. Instance store is temporary by nature — never keep anything important only on instance store.

#### The console demo

The video shows all of this practically in the AWS Console: stopping an instance (with a confirmation box), rebooting one, trying to hibernate one that was not configured for it (the error above), and terminating one directly from the running state — after which it shows "shutting down" and then "terminated". Watching the states change in the console is the best way to learn them, because the words become real: you see "pending", "running", "stopping", "stopped", and "terminated" appear as the instance moves through its life.

#### Stop vs Terminate vs Reboot vs Hibernate — full comparison

| Action | Instance survives? | Data on disk survives? | Data in RAM survives? | Compute charges? | Can you start it again? |
|--------|-------------------|------------------------|----------------------|------------------|------------------------|
| Stop | Yes | Yes | No — cleared | No (storage and Elastic IP still charged) | Yes |
| Hibernate | Yes | Yes | Yes — saved to disk | No (storage and Elastic IP still charged) | Yes, resumes where it left off |
| Reboot | Yes | Yes | No — fresh start | Yes, keeps running | It restarts by itself |
| Terminate | No — gone forever | No — root volume deleted by default | No | No | No — you must create a new instance |

### Real-Life Example

A student launches a t3.micro instance on Friday evening to practise Nginx, then stops it before going to sleep. Over the weekend he pays nothing for compute, but he still pays the small storage cost for the 8 GB EBS volume — a few cents. On Monday he starts the same instance again, and all his files are still there, because stopping does not delete the disk. Later, by mistake, he clicks **Terminate** instead of **Stop** on a different instance that held his class project. The instance, its root volume, and the project are all gone. He cannot undo it. That is why the console asks for confirmation before terminating, and why you should always double-check you are terminating the right instance — and keep backups of anything important.

### Key Terms

- **Lifecycle** — the states an instance passes through from creation to deletion.
- **Pending** — the instance is being set up; the OS is starting.
- **Running** — the instance is up and working.
- **Stopped** — the instance is switched off but still exists; you can start it again.
- **Hibernate** — a stop that saves the RAM to disk, so the instance resumes where it left off.
- **Reboot** — restarting the instance; it stays the same instance.
- **Terminated** — permanently deleted; cannot be restarted or recovered.
- **EBS volume** — the persistent disk attached to an instance; you pay for it even while stopped.
- **Delete on termination** — a setting that decides whether the root volume is deleted when the instance is terminated.
- **Instance store** — temporary storage that is always lost when the instance stops or terminates.

### Remember / Exam Point

- Lifecycle order: pending → running → (stopping → stopped → running again) or → terminated.
- Stopped = no compute charges, but EBS storage and Elastic IP charges continue.
- Stop clears the RAM and does a fresh boot; hibernate saves the RAM to disk and resumes where you left off.
- Hibernate must be turned on when the instance is launched — you cannot add it later.
- Terminate is permanent: the instance, its root volume (by default), and any instance store data are gone for good.
- Always double-check you are terminating the right instance before confirming.
- Laptop rule: stop = shut down; hibernate = close the lid; reboot = restart.

---

## 23. Launching Linux EC2 Instance

**Duration:** 00:09:40 | **Video:** https://www.youtube.com/watch?v=YeRWeN9SeSI

### Definition

This video is the full, practical walkthrough of launching a Linux EC2 instance, step by step, in the AWS Console. It takes you from opening the EC2 dashboard and checking your region, through choosing the AMI, instance type, key pair, network, security group, and storage, to the moment the instance shows as running with its public and private IP addresses.

### In Detail

#### Step 0 — Check your region first

Open the EC2 dashboard in the AWS Console (search "EC2" if it is not visible). Before anything else, **check your region**. The instructor is in the **Europe (Stockholm) region, called EU North-1**. Your instances, key pairs, security groups, and AMIs all live in one region — they do not move to another region by themselves. If you launch in the wrong region, you will not find your instance later. Make checking the region a habit every time you open the console.

#### Step 1 — Start the launch

Go to **Instances** on the left side, then click **Launch instance** in the top-right corner. This opens the launch screen, where you work through the settings from top to bottom.

#### Step 2 — Name the instance

Give the instance a name first. A clear name — for example `my-first-web-server` — makes it easy to find later among other instances.

#### Step 3 — Choose the AMI

An **AMI (Amazon Machine Image)** is an image of an operating system that already has some libraries and settings configured. Using an AMI, you can start working in 30 seconds to 1 minute, instead of installing an operating system yourself and waiting 15–30 minutes. AMIs are covered in detail in video 27; for now, the instructor uses the **Amazon Linux AMI (Amazon Linux 2023)**, the first option in the list.

Each AMI has a description and different versions — read the description to check it fits your work. And **check the username for your AMI**: every AMI already has a user created for accessing it. Amazon Linux uses `ec2-user`; if you choose Ubuntu, the username is different (`ubuntu`). Always check the username and version when you pick an AMI, because you will need the username to log in.

#### Step 4 — Choose the instance type

The instructor uses **`t3.micro`**. It is good for a balanced testing environment, and it is **Free Tier eligible** — it costs nothing within the Free Tier limits. The course tries to use only Free Tier eligible things so that you do not pay anything extra while learning.

#### Step 5 — Create or select a key pair

Select an existing key pair, or create a new one from the launch screen. Give it a name, choose **RSA** (the most common type in the industry; ED25519 is the other option), and choose **.pem** format. When you create it, the private key file downloads automatically, and the key pair is selected for the instance. Remember from video 21: the private key downloads only once, so save it safely right away.

#### Step 6 — Network settings

AWS creates some VPCs and subnets for you by default when you create an account. For now, use the **default VPC**. **Auto-assign public IP** should be **on**, because you will access the instance through its public IP. If this is off, the instance has no public address and you cannot reach it from the internet.

#### Step 7 — Firewall / security group

Select the security group created in the earlier video — **"SSH Inbound Security Group"** (port 22). You can attach more than one security group to an instance, but one is enough here. This is the group from video 19 that opens SSH so you can log in.

#### Step 8 — Configure storage

The default is **8 GB of gp3 storage**. Storage is covered in detail in later videos; for now, keep 8 GB. (gp3 is the general-purpose SSD type that AWS gives by default — fast enough for learning and small websites.)

**Delete on termination:** in the advanced settings, if this is set to **Yes**, the storage is deleted together with the instance when you terminate it. The instructor recommends leaving it as Yes (the default), so you do not keep paying for storage after deleting the instance. This matches what video 22 taught: terminate deletes the root volume by default.

#### Step 9 — Advanced details / user data

This is where you can put a **first-time script or command that runs when the instance first starts**, or upload a Linux script file. This is called **user data**. For example, you could put a script that installs Nginx automatically at first boot. The instructor skips it for now; most of the other advanced options are not used in this course.

#### Step 10 — Review the summary and launch

On the right side, the **summary panel** shows everything before you launch: the OS image (Amazon Linux 2023), the instance type (t3.micro), the security groups, and the storage. Read it once to catch any mistake, then click **Launch instance**.

After launching, the console shows "Successfully initiated the launch of instance" with the instance ID. Go to **Instances** to see it: it shows as running, with **status checks** (initialization) that turn successful after a short time. The status checks are AWS's way of telling you the instance is healthy — if they stay failed, something is wrong with the instance itself.

#### After launch — finding your IP addresses

Clicking the instance shows a detailed overview at the bottom, including:

- **Public IPv4 address** — for access from the internet. This is the address you put in your SSH command and in your browser.
- **Private IPv4 address** — for communication inside your VPC, between your own AWS resources. Other instances in the same VPC talk to each other using private IPs, which is faster and safer than going over the public internet.

From the **Instance state** button (top right), you can stop, reboot, or terminate the instance. Stopping may change the public IP, but it does not delete the storage. Terminating deletes the instance, its public IP, and — because Delete on termination is Yes — its storage too.

#### The launch checklist

| Step | What to set | The video's choice |
|------|------------|-------------------|
| Region | Check first | EU North-1 (Stockholm) |
| Name | A clear name | Your own name |
| AMI | Operating system image | Amazon Linux 2023 |
| Instance type | Size of the machine | t3.micro (Free Tier) |
| Key pair | Login key | RSA, .pem, new or existing |
| Network | VPC and public IP | Default VPC, auto-assign public IP on |
| Security group | Firewall rules | "SSH Inbound Security Group" (port 22) |
| Storage | Disk size and type | 8 GB gp3, delete on termination = Yes |
| User data | First-boot script | Skipped for now |
| Review | Summary panel | Check everything, then launch |

#### Cost warning

**Delete the things you create in these lectures as you go along**, so you get practice creating them and you do not get charged extra. A running instance costs money every hour; a stopped one still costs storage money. The habit of cleaning up after practice is one of the most valuable habits in cloud computing — and it is exactly what a real cloud engineer does with test resources.

### Real-Life Example

A student in Pakistan wants to launch his first server for a class project. He opens the console, checks he is in the right region, names the instance `student-project-1`, picks Amazon Linux 2023, chooses t3.micro so it stays inside the Free Tier, creates a key pair called `student-key` (RSA, .pem), keeps the default VPC with auto-assign public IP on, attaches the "SSH Inbound Security Group", keeps the 8 GB gp3 disk with delete on termination set to Yes, reviews the summary, and clicks Launch. One minute later the instance is running, the status checks pass, and he copies the public IPv4 address from the overview panel. He is now ready to connect — which is the next video's topic — and when the project is done, he will terminate the instance so the meter stops.

### Key Terms

- **AMI (Amazon Machine Image)** — a ready-made OS image with libraries and settings already configured.
- **Instance type** — the size of the virtual machine, for example t3.micro.
- **Free Tier** — AWS's free allowance for new accounts; t3.micro is included.
- **Default VPC** — the ready-made private network AWS creates for every new account.
- **Auto-assign public IP** — the setting that gives the instance a public address so you can reach it from the internet.
- **gp3** — the default general-purpose SSD storage type for EC2.
- **Delete on termination** — the setting that deletes the root volume when the instance is terminated.
- **User data** — a script that runs the first time an instance starts.
- **Status checks** — AWS health checks that show whether a running instance is working properly.
- **Public IPv4** — the instance's internet address. **Private IPv4** — its address inside the VPC.

### Remember / Exam Point

- Always check the region before launching — the instructor uses EU North-1 (Stockholm).
- AMI = a ready-made OS image with libraries and settings already configured; it saves the 15–30 minutes of a manual OS install.
- Launch steps in order: name → AMI → instance type (t3.micro, Free Tier) → key pair (RSA, .pem) → network settings (default VPC, auto-assign public IP) → security group (SSH, port 22) → storage (8 GB gp3, delete on termination = Yes) → review the summary → launch.
- The username depends on the AMI: Amazon Linux = `ec2-user`, Ubuntu = `ubuntu`.
- User data = a script that runs the first time the instance starts.
- After launch, check the instance is running and note its public IPv4 and private IPv4 addresses.
- Delete practice instances after use to avoid extra charges.

---

## 24. Introduction to Linux Operating System Part I

**Duration:** 00:07:40 | **Video:** https://www.youtube.com/watch?v=m0oxSn0TpCg

### Definition

An **operating system (OS)** is a software layer that sits between you and the applications you use, and the computer hardware. The OS runs on the hardware, you install applications inside the OS, and then you use those applications. The three main operating systems are Linux, Windows, and macOS — and most cloud providers and most web servers use **Linux**.

**Linux** is a powerful open-source operating system used by millions of people. Open source means it is free to use, you can view its code, and you can change it to fit your needs. It runs on almost 90% of servers, on all the major cloud providers (AWS, Azure, GCP), on supercomputers, and even inside Android phones, which use the Linux kernel.

### In Detail

#### Why Linux is the main OS in the cloud

Four reasons come up again and again:

1. **Lower cost** — there is no licence cost, because Linux is open source. A company running a thousand servers saves a fortune compared to paying for a thousand Windows licences.
2. **Higher reliability** — the Linux kernel is very stable, so you get fewer crashes and fewer problems. A server is expected to run for months without a restart.
3. **Greater control** — you can change almost anything in Linux. If you need a custom setup, Linux lets you build it.
4. **A huge ecosystem with a lot of support** — most common applications are highly supported on Linux. The Nginx web server, the MySQL database, and the Redis cache all run best on Linux, and when you have a problem, someone on the internet has already solved it and written about it.

#### Linux distributions

You will usually hear the names of Linux **distributions** (often called "distros") rather than just "Linux". A distribution is a complete package: the Linux kernel plus tools, a package manager, and default settings, put together by a company or a community.

| Distribution | Notes |
|-------------|-------|
| **Amazon Linux** | Made by AWS, used a lot in AWS, and used in the last video (Amazon Linux 2023). |
| **Ubuntu** | Very popular, beginner-friendly, widely used on servers and laptops. |
| **Red Hat** | A paid enterprise Linux, widely used by large companies. |
| **CentOS** | The free version of Red Hat's enterprise Linux. |
| **Debian** | A stable, community-run distribution; Ubuntu is built on Debian. |

Underneath, Linux is almost the same in all of them — the same kernel, the same core commands, the same folder structure. Which distribution fits you best depends on your use and requirements. For this course, Amazon Linux is the main one, because it is the default on EC2.

#### The terminal and the Bash shell

Linux is mostly used through a **terminal** and the **Bash shell**. The terminal is a black screen you interact with using the keyboard, not the mouse as in Windows or macOS. You type commands in the terminal to move between directories, move files, and create files. It looks old-fashioned at first, but it is fast and powerful: one short command can do what would take ten clicks in a graphical window. Every cloud engineer works in the terminal every day, which is why the next video is a hands-on command session.

#### Reading the terminal prompt

When you connect to an EC2 instance, the terminal shows a prompt like this:

```
ec2-user@ip-10-0-1-25:~$
```

Each part tells you something:

| Part | Meaning |
|------|---------|
| `ec2-user` | The username you are logged in as. |
| `@` | Separates the username from the hostname. |
| `ip-10-0-1-25` | The hostname — the name of the computer. It can be resolved to its IP address. |
| `~` | The current directory — your home directory. When you change directory, the prompt shows the new directory. |
| `$` | The end of the prompt; it means you are a normal user (root users see `#` instead). |

#### The Linux folder structure

Linux organises everything as one tree starting from the root. The folders you need to know:

| Folder | What it holds |
|--------|---------------|
| `/` | The **root directory** — the top of everything. Every other folder hangs off this one. |
| `/bin` | User binaries — your basic commands, like `ls` and `cp`. |
| `/boot` | Boot loader files. Do not change this folder much; it holds the files Linux needs to start up. |
| `/dev` | Device files, for devices you attach such as USB drives. |
| `/etc` | System configuration files. When you install an application or the system, its configuration files mostly live here. |
| `/home` | Every user's personal folder lives here — for example, `/home/ec2-user`. |
| `/lib` | Essential system libraries that commands and applications need to run. |
| `/usr` | User programs and applications. A user's own commands are in `/usr/bin`, and system commands are in `/sbin` (system binaries). |
| `/var` | Variable data — data that changes often, like logs. |
| `/tmp` | Temporary files, which the system may clean up. |

The video ends by asking you to go through this whole folder tree once again, so you understand what each folder is used for. It will make sense on its own once you start using Linux — after you have created a file in `/home`, edited a config in `/etc`, and read a log in `/var`, the tree stops being a list to memorise and becomes a map you actually use.

### Real-Life Example

Imagine a new computer in a university lab. The operating system is like the building itself: it provides the electricity, the rooms, and the doors. The applications — the browser, the text editor, the web server — are like the furniture and tools inside the rooms. You never touch the electricity directly; you use the switches the building gives you. In the same way, you never talk to the hardware directly; the OS gives you programs and commands to do it. And Linux is the building that almost every website on the internet lives in: when you open a website, there is a very good chance the server answering you is running Linux — about 90% of servers do.

### Key Terms

- **Operating system (OS)** — the software layer between the user/applications and the hardware.
- **Linux** — a free, open-source, stable operating system used on ~90% of servers.
- **Open source** — software that is free to use, view, and change.
- **Kernel** — the core of the operating system, which talks directly to the hardware.
- **Distribution (distro)** — a complete packaged version of Linux, for example Amazon Linux, Ubuntu, Red Hat, Debian.
- **Terminal** — the text screen where you type commands.
- **Bash shell** — the program that reads your typed commands and runs them.
- **Prompt** — the line in the terminal that shows who you are, where you are, and waits for your next command, for example `ec2-user@ip-10-0-1-25:~$`.
- **Root directory (`/`)** — the top of the Linux folder tree.
- **Home directory (`~`)** — your personal folder, under `/home`.

### Remember / Exam Point

- OS = the software layer between the user/applications and the hardware.
- Linux = free, open source, stable, used in ~90% of servers and by AWS, Azure, and GCP.
- Cloud reasons: lower cost, higher reliability, greater control, huge ecosystem (Nginx, MySQL, Redis).
- Distributions: Amazon Linux, Ubuntu, Red Hat (paid, enterprise; CentOS is its free version), Debian — same Linux underneath.
- Terminal + Bash shell: you work by typing commands, not by clicking with a mouse.
- Prompt format: `username@hostname:current-directory$` — for example `ec2-user@ip-10-0-1-25:~$`.
- Key folders: `/` root, `/bin` commands, `/boot` boot files, `/dev` devices, `/etc` config files, `/home` user folders, `/lib` libraries, `/usr` user programs, `/var` changing data, `/tmp` temporary files.

---

## 25. Introduction to Linux Operating System Part II

**Duration:** 00:17:24 | **Video:** https://www.youtube.com/watch?v=2jIKjBQyy9U

### Definition

This is the hands-on video: the instructor connects to a real EC2 instance and works through the basic Linux commands you will use every day — creating files and folders, viewing file contents, installing software, using `sudo`, managing users, and understanding file permissions. If video 24 was the map, this video is the first walk through the city.

### In Detail

#### Connecting: the third way

The instructor connects to the EC2 instance from the AWS Console using the **Connect button** — a third, easier way to connect, besides SSH from the terminal and PuTTY. You select the instance, click Connect, and a terminal opens inside your browser. It connects through the public IP, and **no private key is needed**, because AWS already has the keys. This is the easiest way to connect when you are learning, but SSH from your own terminal is the skill you will use most in real work.

The first command is `whoami` — it tells you which user you are connected as. On an Amazon Linux instance, the answer is `ec2-user`.

#### File management commands

| Command | What it does | Example |
|---------|-------------|---------|
| `mkdir` | Create a directory | `mkdir cloud-course` creates a folder called `cloud-course` |
| `mkdir -p` | Create nested folders in one command | `mkdir -p nest1/nest2/nest3` creates nest1, and inside it nest2, and inside that nest3 |
| `ls` | List files and folders | `ls` |
| `ls -la` | List everything, including hidden files and folders | `ls -la` |
| `touch` | Create an empty file | `touch file.txt` |
| `nano` | Edit a file in a simple text editor | `nano file.txt` |
| `cat` | Show the whole contents of a file | `cat file.txt` |
| `cp` | Copy a file (the original stays) | `cp file.txt cloud-course/` |
| `mv` | Move a file, or rename it (the original goes away) | `mv file.txt nest1/` or `mv file2.txt file-new.txt` |
| `cd` | Change directory | `cd nest1` |
| `rm` | Delete a file | `rm file-new.txt` |
| `rm -r` | Delete a folder and everything inside it | `rm -r nest1` |

A few details worth noticing:

- **`nano`**: the instructor writes "Hi, my first time using Linux" in the file, then saves with **Ctrl+X**, then **Y**, then **Enter**. Those three keys are the whole nano save sequence — learn them once and you will use them forever.
- **`cp` can rename too**: `cp file.txt file2.txt` creates a copy with the new name, and the original is still there. `mv` can also rename: `mv file2.txt file-new.txt` changes the name of the same file, and there is only one file afterwards. The difference is simple: `cp` copies (original stays), `mv` moves or renames (original goes away).
- **`rm -r` is dangerous**: the `-r` means recursive — the command applies to every folder and file inside. In the video it deletes nest2 and nest3 together. There is no recycle bin in the Linux terminal. A deleted file is gone. Never run `rm -r` on a folder unless you are sure what is inside it, and never run it with a path you have not checked twice.

#### Viewing file contents

| Command | What it does |
|---------|-------------|
| `less` | Shows a file page by page, one screen at a time. Press Enter to go to the next section and `q` to exit. Useful for large files that do not fit on one screen. |
| `head -n 10 file` | Shows only the first 10 lines of a file. |
| `tail -n 10 file` | Shows only the last 10 lines. Change the number after `-n` to see more or fewer lines. |
| `tail -f file` | Follows a file live: as new lines are added (for example by a running application writing logs), you see them in real time. Useful for watching application logs while the app is running. |
| `grep` | Finds a specific word or pattern inside a file. Example: `grep extra dnf.log` highlights the lines containing "extra". |
| `grep -i` | The same search, but case-insensitive — `grep -i amazon file` finds "Amazon" and "amazon" both. |

`tail -f` is one of the most useful commands in real cloud work. When a web server is running, it writes a log file line by line. With `tail -f`, you watch those lines appear live, so you can see errors the moment they happen instead of opening the file again and again.

#### Package management — DNF on Amazon Linux

Every Linux distribution has a different package manager. Amazon Linux uses **DNF**:

| Command | What it does |
|---------|-------------|
| `dnf install <package>` | Install a package, for example `sudo dnf install nginx` |
| `dnf remove <package>` | Delete a package |
| `dnf update` | Update all current packages |

Other distributions use other managers — Ubuntu uses `apt`, for example — but the idea is the same: one command installs software from the distribution's trusted repository, instead of you downloading files from random websites. (Video 26 uses `dnf install nginx` to install a web server — you will see these commands in action there.)

#### sudo and root

Some commands need higher privileges. Running `dnf update` as a normal user gives an error: *"This command has to be run with superuser privileges under the root user."* There are two fixes:

- Put **`sudo`** in front of the command: `sudo dnf update`. This runs just that one command with superuser privileges.
- Switch to the root user completely with **`sudo su`**. Now every command you type runs as root.

The **root user** is the first user in Linux and has the most privileges in the whole system. It can access every directory and run every command. That power is also the danger: as root, one wrong command can delete the whole system, and the system will not stop you.

**Best practice: do not work as root all the time.** Run commands as your normal user (for example `ec2-user`), and add `sudo` only when a command needs it. Some folders (like the log folders) also need sudo just to enter them. Use root power like a sharp knife — pick it up when you need it, put it down when you are done.

#### User management

| Command | What it does |
|---------|-------------|
| `useradd` | Add a new user, for example `sudo useradd ali` |
| `userdel` | Delete a user, for example `sudo userdel ali` |

Both need `sudo`, because only an administrator can change who is allowed on the system. In a real company, every team member gets their own user account on the server, so you can tell who did what — and when someone leaves the team, their account is deleted.

#### File permissions

Linux controls which user can read, write, and execute each file. Running `ls -la` shows the permissions of every file and folder. A line looks like this:

```
drwxr-xr-x  ec2-user ec2-user  cloud-course
-rw-r--r--  ec2-user ec2-user  file.txt
```

Reading the first part, left to right:

- **The first character tells you the type**: `d` means directory, `-` means a normal file.
- **Then come three groups of three letters**: **r** = read, **w** = write, **x** = execute. The three groups are for the **owner**, the **group**, and **others** (everyone else).

| Group | Who it is |
|-------|-----------|
| Owner | The user who owns the file |
| Group | The group the file belongs to |
| Others | Everyone else on the system |

Permissions also have **numbers**: read = 4, write = 2, execute = 1. You add them to make a combination:

| Number | Meaning |
|--------|---------|
| 7 | read + write + execute (4+2+1) — full control |
| 6 | read + write (4+2) |
| 5 | read + execute (4+1) |
| 4 | read only |
| 0 | no permission at all |

So a permission like **764** means: owner 7 (read + write + execute), group 6 (read + write), others 4 (read only). And **755** — the most common permission for folders and scripts — means the owner has full control, while the group and others can read and execute but not change anything.

Two commands change permissions and ownership:

| Command | What it does | Example |
|---------|-------------|---------|
| `chmod` | Change the permissions of a file or folder | `chmod 764 file.txt` gives owner 7, group 6, others 4 |
| `chown` | Change the owner of a file or folder | `sudo chown ec2-user:ec2-user file.txt` gives the file to `ec2-user` (user and group) |

Ownership matters in real work. A file created by root is owned by root, and your normal user cannot edit it. The fix is `chown` — give the file to your own user — or use `sudo` to edit it. In video 26, this is exactly why the Nginx commands need `sudo`: the web folder is owned by root.

One note: the video's transcript cuts off near the end, during the last permissions examples, so the final `chmod`/`chown` demonstrations are only partly captured. The number system above (4/2/1) and the `chmod`/`chown` commands are the complete picture of what the video teaches — the commands shown here are the standard ones the video builds toward.

### Real-Life Example

A student logs in to his first EC2 instance and types `whoami` — the answer is `ec2-user`. He creates a folder for his course with `mkdir cloud-course`, steps inside with `cd cloud-course`, creates a file with `touch notes.txt`, and writes his first line in it with `nano notes.txt`. He checks it with `cat notes.txt` and sees "Hi, my first time using Linux". Then he tries `dnf update` and gets the superuser error — so he runs `sudo dnf update` and it works. Finally he runs `ls -la` and reads the permissions of his files. In ten minutes he has done the whole daily routine of a Linux user: make folders, make files, edit them, read them, install software with sudo, and check permissions. Every cloud job starts with exactly these commands.

### Key Terms

- **`whoami`** — shows which user you are logged in as.
- **`mkdir` / `mkdir -p`** — create a folder; `-p` creates nested folders in one go.
- **`ls -la`** — list all files, including hidden ones, with permissions.
- **`touch`** — create an empty file. **`nano`** — a simple text editor (save with Ctrl+X, Y, Enter).
- **`cat`** — show a whole file. **`less`** — show a file page by page (quit with `q`).
- **`head` / `tail`** — show the first or last lines of a file; `tail -f` follows a file live.
- **`grep`** — search for a word inside a file; `grep -i` ignores upper/lower case.
- **`cp`** — copy (original stays). **`mv`** — move or rename (original goes away). **`rm -r`** — delete a folder and everything in it, carefully.
- **DNF** — Amazon Linux's package manager: `dnf install`, `dnf remove`, `dnf update`.
- **`sudo`** — run one command with superuser privileges. **`sudo su`** — become the root user.
- **Root user** — the most powerful user in Linux; can do anything, so use it carefully.
- **`useradd` / `userdel`** — add or delete a user.
- **Permissions** — r = 4, w = 2, x = 1; three groups: owner, group, others. `d` = directory, `-` = file.
- **`chmod`** — change permissions, for example `chmod 764 file.txt`. **`chown`** — change the owner, for example `sudo chown ec2-user:ec2-user file.txt`.

### Remember / Exam Point

- `whoami` = who you are logged in as. Connect from the console with the Connect button — no key needed.
- `mkdir`, `mkdir -p`, `ls`, `ls -la`, `touch`, `nano`, `cat`, `cp`, `mv`, `cd`, `rm`, `rm -r` — know what each one does.
- `cp` copies (original stays), `mv` moves or renames (original goes away). Both can rename a file.
- `rm -r` is recursive and deletes everything inside a folder — use it carefully.
- `less` = page by page (quit with `q`); `head -n 10` = first 10 lines; `tail -n 10` = last 10 lines; `tail -f` = live logs; `grep` = search for a word, `grep -i` = ignore case.
- Amazon Linux package manager = DNF: `dnf install`, `dnf remove`, `dnf update`.
- `sudo` = run one command with superuser privileges; `sudo su` = become root. Do not stay as root — use sudo only when needed.
- `useradd` = add a user, `userdel` = delete a user.
- Permissions: r = 4, w = 2, x = 1. Three groups: owner, group, others. `d` = directory, `-` = file. `chmod` changes permissions, `chown` changes ownership.

---

## 26. Connecting and Configuring EC2

**Duration:** 00:08:37 | **Video:** https://www.youtube.com/watch?v=RvfzIs8IXu4

### Definition

This video puts everything together. You connect to the EC2 instance created in the last video, install the **Nginx web server**, replace its default page with your own HTML page, and fix the security group so the page is reachable in a browser. By the end of the video, your own website is live on the internet, served from your own EC2 instance.

### In Detail

#### Connecting to the instance

Go to the EC2 dashboard, open **Instances**, and select the instance. You can connect in three ways — SSH from the terminal, PuTTY on Windows, or the **Connect button** in the console. The instructor uses the Connect button here: click Connect at the bottom and it takes 1–2 minutes to open an SSH session inside the browser.

#### Step 1 — Update first

Always update before installing anything:

```bash
sudo dnf update
```

The instructor notes that most of the time the instance's libraries and applications are already updated, but it never hurts to double-check. Here the result says all dependencies are resolved and there is nothing to do. Updating first matters because installing new software on top of old libraries can cause strange errors — and because updates include security fixes.

#### Step 2 — Install Nginx

```bash
sudo dnf install nginx
```

Press `y` when it asks about the dependencies. **Nginx** (pronounced "engine-X") is a free, open-source web server — the program that listens for browser requests and sends back web pages. It is one of the most widely used web servers in the world, and it is the same server the instructor mentioned in video 24 as a classic Linux application.

#### Step 3 — Manage the service with systemctl

Linux services are managed with the `systemctl` command. Four sub-commands matter here:

| Command | What it does |
|---------|-------------|
| `systemctl status nginx` | Check the service. Right after installing, it shows as loaded but **inactive** — installed, but not running yet. |
| `systemctl start nginx` | Start the service. Check the status again and it is now running. |
| `systemctl enable nginx` | Make the service start automatically every time the system or instance restarts. This is the important one. |
| `systemctl restart nginx` | Stop the service and start it again, so it picks up changes (for example, a new web page). |

**Start vs enable** is the key difference to remember:

- `start` runs the service **now**. If the instance reboots, the service stays off until you start it again by hand.
- `enable` makes the service start **on every boot**. It does not start the service right now — it only sets up the auto-start. That is why you usually run both: `start` to run it now, `enable` so it survives a reboot.

#### Step 4 — Find where Nginx keeps its web pages

The web files live in:

```
/usr/share/nginx/html
```

Inside it there is a default `index.html` — the page Nginx shows when someone visits your server. Your job is to replace it with your own page.

#### Step 5 — Replace the default page

Because this directory is owned by root, you need `sudo` in front of these commands:

1. **Back up the default page first.** Rename it with `mv` so you can get it back if something goes wrong:

   ```bash
   sudo mv /usr/share/nginx/html/index.html /usr/share/nginx/html/index.html.bak
   ```

   (The instructor writes the backup name as `index.bak` — either name works, as long as it is no longer called `index.html`.)

2. **Create a new `index.html`** and edit it:

   ```bash
   sudo touch /usr/share/nginx/html/index.html
   sudo nano /usr/share/nginx/html/index.html
   ```

3. **Write the HTML.** The instructor gets the HTML content from **Amazon Q**, Amazon's own AI assistant in the AWS Console, which you can also use as a basic chatbot to ask about AWS topics or problems. He pastes the HTML into the file, saves with Ctrl+X, Y, Enter, and checks it with `cat` — it shows a simple page that says "Welcome to my website. This is my basic HTML page."

#### Step 6 — Restart the service

Restart Nginx so it serves the new page, and check the status again to confirm it is running:

```bash
sudo systemctl restart nginx
sudo systemctl status nginx
```

#### Step 7 — Open it in the browser

Your instance's public IP is accessed over **port 80 (HTTP), not port 443 (HTTPS)**. You cannot use HTTPS unless you have a domain name and a certificate — a bare IP address has no HTTPS. So you open:

```
http://<your-public-ip>
```

#### Troubleshooting — "This site can't be reached"

The first try fails with the browser error **"This site can't be reached"**. This is the classic beginner moment, and the fix is in the security group:

1. Go to the instance, open the **Security** tab, and check whether an inbound rule for port 80 exists. It does not — the security group from video 19 only opens SSH (port 22).
2. Open the security group, click **Edit inbound rules → Add rule**, choose **HTTP** (port 80 is filled in automatically), set the source to anywhere (`0.0.0.0/0`), and save.
3. Wait a short time, refresh the browser, and the page loads: "Welcome to my website. This is my basic HTML page."

This is exactly the troubleshooting checklist from video 20 in real life: website not loading → check ports 80 and 443 in the security group. Nginx was running fine the whole time; the browser simply could not get through the firewall.

#### Final check — the restart test

Because the service was enabled, restarting the instance should bring the website back automatically. The instructor reboots the instance from the console. While it shuts down and restarts, refreshing the browser shows "This site can't be reached" again for a short time — that is expected — until the instance comes back up and Nginx starts by itself. This is the proof that `systemctl enable` works: the website survives a reboot with no human help.

#### The full flow, in order

```bash
sudo dnf update
sudo dnf install nginx
sudo systemctl status nginx
sudo systemctl start nginx
sudo systemctl enable nginx
sudo mv /usr/share/nginx/html/index.html /usr/share/nginx/html/index.html.bak
sudo touch /usr/share/nginx/html/index.html
sudo nano /usr/share/nginx/html/index.html
sudo systemctl restart nginx
```

Then: add the HTTP (port 80, source `0.0.0.0/0`) inbound rule in the security group, and open `http://<your-public-ip>` in the browser.

### Real-Life Example

A small shop owner in Jaranwala wants a simple website for his shop — just a page with the shop name, timings, and a phone number. He launches a t3.micro instance, connects with the Connect button, updates with `sudo dnf update`, installs Nginx, starts it, and enables it so the site survives a reboot. He replaces the default page with his own HTML, restarts Nginx, and opens his public IP in the browser — but the page does not load. Instead of panicking, he remembers video 20: website not loading means check port 80. He adds the HTTP inbound rule to his security group, refreshes, and his shop's page appears. Total cost: a Free Tier instance and ten minutes of work. And when his instance reboots for a system update next month, the site comes back by itself, because he ran `systemctl enable nginx`.

### Key Terms

- **Nginx** — a free, open-source web server that sends web pages to browsers.
- **`systemctl`** — the command for managing Linux services: `status`, `start`, `enable`, `restart`.
- **`start` vs `enable`** — `start` runs a service now; `enable` makes it start automatically on every reboot.
- **`/usr/share/nginx/html`** — the folder where Nginx keeps its web pages; `index.html` is the default page.
- **Amazon Q** — Amazon's AI assistant in the AWS Console, useful for AWS questions and basic help.
- **HTTP (port 80)** — the protocol used to open a plain IP address in a browser. HTTPS (port 443) needs a domain and a certificate.
- **"This site can't be reached"** — the browser error you get when the security group blocks the connection; first check the inbound rule for port 80.

### Remember / Exam Point

- Connect ways: CLI SSH, PuTTY, or the console Connect button.
- Always update first: `sudo dnf update`, then install with `sudo dnf install nginx`.
- `systemctl status / start / enable / restart` — and remember the difference: `start` runs the service now, `enable` makes it start on every reboot.
- Nginx web pages live in `/usr/share/nginx/html` — back up `index.html` before replacing it.
- Use `sudo` for commands in root-owned folders.
- A plain IP address is reached over HTTP (port 80), not HTTPS (port 443).
- Website not loading? First check the security group inbound rule for port 80.
- `systemctl enable` is what makes your website survive a reboot.

---

## 27. Amazon Machine Images

**Duration:** 00:09:19 | **Video:** https://www.youtube.com/watch?v=2N2C2D9a_PA

### Definition

An **AMI (Amazon Machine Image)** is a ready-made template that already has applications, libraries, and settings configured. You save a configured machine as an image, and then you can use that image again and again to launch new instances that are already set up exactly the way you want.

The instructor's example is a **stamp**: you make a stamp once, then you can use it on every document without making it again. An AMI works the same way — configure an EC2 instance once to fit your needs, save it as an image, and launch as many instances as you want from it.

### In Detail

#### The three types of AMIs

| Type | Made by | Notes |
|------|---------|-------|
| **AWS-provided AMIs** | AWS itself | Official images, maintained by AWS, including Amazon Linux 2, Amazon Linux 2023 (the latest), Ubuntu, Windows Server, and Red Hat. AWS handles all the testing and security for these. |
| **Community / Marketplace AMIs** | Other administrators and engineers | Images made by other people for their own needs and then published on the Marketplace. Some are free and some are paid. Example: an engineer who set up an Nginx instance can save it as an AMI and publish it, so another developer who does not know how to do that setup can launch an instance from it directly. |
| **Custom AMIs** | You | Images you create yourself from your own configured instance, for your own specific requirements, so you can reuse that exact setup whenever you want. |

When you launched your first instance in video 23, you used an AWS-provided AMI — Amazon Linux 2023. When you save your Nginx instance as an image in this video, you are making a custom AMI. And if you ever need a ready-made setup you do not know how to build yourself, the Marketplace is where you look.

One caution the video does not spell out, but that follows from the Marketplace idea: a Marketplace AMI is made by a stranger. Only use Marketplace images from publishers you trust, and check the reviews and the publisher's name, because a bad image could contain unwanted software. AWS-provided AMIs and your own custom AMIs are always the safest choice.

#### AMI sharing — across accounts

You can share an AMI with another AWS account by copying the AMI and giving that account's ID. Example: you configured an AMI with Nginx, and you share it with a developer friend's account so they can use it too. The friend can then launch instances from your image in their own account, without doing any of the setup themselves. This is how teams share a standard setup: one person builds the image properly, everyone else uses it.

#### AMIs are regional — copy to use elsewhere

**AMIs are region-specific.** If you create an AMI in the Mumbai region, you cannot use it in the Europe region — you must copy it to the other region first, then use it there. Copying takes a few minutes. The instructor is in **EU North-1 (Stockholm)**, so his AMI can only be used in that region. To use it in Asia, for example, he copies it to the Asia Pacific (Singapore) region first, by choosing the destination region and starting the copy.

This is the same region rule you met in video 23: every resource lives in one region. An AMI is no different.

#### Use cases for sharing and copying

- **Scaling / load balancing:** when production traffic grows and you need to scale from one instance to two or three, AWS uses the AMI through an **Auto Scaling group** to keep creating identical EC2 instances, all in the same state. Every new instance is a perfect copy of the first one, because they all come from the same image.
- **Backup:** before making a major change to an instance, save it as an AMI so you have a backup to go back to. If the change breaks something, you can launch a fresh instance from the saved image and you are back where you started.

#### The Golden AMI strategy

The **Golden AMI** is a best practice the video introduces: build one web server with all its configurations, security patches, and settings done properly, and save it as an AMI. Then always launch from that same trusted image — whether you need to scale up, scale down, or recover from a problem — so you know every new instance will work.

Think of it like a master copy. A company keeps one Golden AMI that its security team has checked and approved. Nobody launches from a random image; everyone launches from the Golden AMI. That way, every server in the company has the same patches, the same settings, and the same security — no surprises, no forgotten updates, no "it worked on my server but not on yours".

#### Creating an AMI in practice

The instructor uses the Nginx instance from video 26:

1. Select the instance in the console.
2. Go to **Actions → Image and templates → Create image**.
3. Give it a descriptive name — the instructor names it after what it does (an Nginx website image). A good name tells the next person what the image contains without opening it.
4. If the instance has more than one volume, choose which ones to include.
5. Click **Create image**.

Creating the image takes about **5–10 minutes or more**, depending on the size of the volume — a bigger volume means a longer wait. The AMI first shows status **pending**; refresh the page to check, and when it changes to **available**, you can use it.

#### Launching from your own AMI

1. Select the AMI, then click **Launch instance from AMI**. Or go to **EC2 → AMIs** in the dashboard, where you can also disable an AMI or **deregister** it (delete it) when you no longer need it.
2. Instead of Quick Start, go to **My AMIs → Owned by me** and select your image (here the Nginx image).
3. All the other launch steps are exactly the same as a normal launch — instance type, key pair, security group, storage — as covered in video 23.

#### AMI types at a glance

| | AWS-provided | Community / Marketplace | Custom |
|---|---|---|---|
| Made by | AWS | Other engineers | You |
| Cost | Free (the OS itself; you still pay for the instance) | Free or paid | Free to create (you pay for the storage it uses) |
| Trust | Highest — tested by AWS | Check the publisher and reviews | Highest — you built it |
| Example | Amazon Linux 2023, Ubuntu, Windows Server | A ready-made Nginx image from another engineer | Your Nginx website image from video 26 |

### Real-Life Example

A student builds his first website on EC2 in video 26 — Nginx installed, his own HTML page, security group fixed. It took him half an hour, with a few mistakes along the way. Now he saves that working instance as a custom AMI called `my-nginx-website`. The next day, his classmate wants the same setup for her project. Instead of repeating all the steps, he shares the AMI with her AWS account ID. She launches an instance from it, and in one minute she has a working Nginx server with the website already on it — no installing, no configuring, no mistakes. A month later, the student's own instance breaks after a bad update. He does not panic: he launches a fresh instance from `my-nginx-website`, and his website is back in minutes. That is the whole point of an AMI — do the work once, reuse it forever.

### Key Terms

- **AMI (Amazon Machine Image)** — a reusable template (OS + applications + libraries + settings); like a stamp, make it once, use it many times.
- **AWS-provided AMI** — an official image made and maintained by AWS (Amazon Linux 2/2023, Ubuntu, Windows Server, Red Hat).
- **Community / Marketplace AMI** — an image made by another engineer and published on the Marketplace; free or paid.
- **Custom AMI** — an image you create yourself from your own configured instance.
- **Golden AMI** — one fully configured, patched, and trusted image used for every launch, scaling, and recovery.
- **Deregister** — delete an AMI you no longer need.
- **My AMIs → Owned by me** — where your own custom AMIs appear in the launch screen.
- **Auto Scaling group** — an AWS feature that creates identical instances from an AMI when traffic grows.

### Remember / Exam Point

- AMI = a reusable template (OS + applications + libraries + settings) — like a stamp, make it once, use it many times.
- Three types: AWS-provided (Amazon Linux 2/2023, Ubuntu, Windows Server, Red Hat), Community/Marketplace (free or paid, made by other engineers), Custom (your own).
- Create image: instance → Actions → Image and templates → Create image → descriptive name → wait for pending → available (about 5–10 minutes).
- Launch from it: My AMIs → Owned by me → Launch instance from AMI.
- AMIs are regional — copy an AMI to another region before using it there; share it with another account by giving the account ID.
- Golden AMI = one fully configured, patched, and trusted image used for every launch, scaling, and recovery.
- Use cases: scaling identical instances, backup before big changes.

---

## Week 1 Glossary

- **AMI (Amazon Machine Image)** — A saved template of a virtual server: the operating system, applications, libraries and settings, all packed together. Launch an instance from an AMI and you get an exact copy of that setup.
- **Availability Zone (AZ)** — One or more separate data centers inside an AWS Region. Each AZ has its own power, cooling and network, so a problem in one AZ does not stop the others.
- **AWS Free Tier** — The free usage AWS gives to a new account for 12 months (plus some services that are always free). It lets you learn and practise without paying, as long as you stay inside the free limits.
- **Cloud computing** — The on-demand delivery of computing services (servers, storage, databases, networking, software) over the internet, with pay-as-you-go pricing.
- **EC2 (Elastic Compute Cloud)** — The AWS service that gives you virtual servers (instances) in the cloud. You choose the size, launch it in minutes, and stop or delete it when you do not need it.
- **Elasticity** — The ability to quickly add resources when demand rises and remove them when demand falls, automatically or by hand.
- **IaaS (Infrastructure as a Service)** — You rent the basic building blocks (virtual servers, storage, networks) and you manage the operating system and applications yourself. Example: EC2.
- **Instance** — One virtual server running on EC2.
- **Key pair** — A pair of keys (a public key kept by AWS and a private key file, .pem, kept by you) used to log in to a Linux EC2 instance securely over SSH, without a password.
- **Linux** — A free, open-source operating system. Most cloud servers run Linux, and you control it from the command line.
- **Multi-tenancy** — Many customers sharing the same physical infrastructure, while each customer's data and resources stay logically separate from the others.
- **NACL (Network Access Control List)** — A firewall at the subnet level that controls traffic in and out of a whole subnet. Unlike a security group, it is stateless.
- **On-Demand Instance** — An EC2 instance you pay for by the hour or second, with no long-term promise. Start it and stop it whenever you want.
- **PaaS (Platform as a Service)** — You rent a ready platform to build and run applications, and the provider manages the servers, operating system and runtime for you. Example: AWS Elastic Beanstalk.
- **Pay-as-you-go** — You pay only for what you actually use, like an electricity bill, instead of buying everything in advance.
- **Region** — A separate geographic area where AWS has data centers, for example Asia Pacific (Mumbai) or Europe (Stockholm). You choose the region closest to your users.
- **Reserved Instance** — An EC2 instance you book for 1 or 3 years in advance in exchange for a big discount (up to about 72% off On-Demand).
- **Resource pooling** — The provider's computing resources are pooled together and shared by many customers, with each customer getting what they need when they need it.
- **SaaS (Software as a Service)** — You simply use finished software over the internet, and the provider manages everything underneath. Example: Gmail, Google Docs.
- **Savings Plan** — A promise to spend a fixed amount per hour on compute for 1 or 3 years, in exchange for a discount (up to about 72%).
- **Scalability** — The ability of a system to handle more work by adding more resources.
- **Security group** — A virtual firewall for an EC2 instance that controls which traffic is allowed in and out. It is stateful: if you allow a request in, the answer is automatically allowed out.
- **Shared Responsibility Model** — The rule that splits security work between AWS (security *of* the cloud: hardware, data centers, the cloud services themselves) and the customer (security *in* the cloud: your data, your settings, who can access what).
- **Spot Instance** — Spare EC2 capacity that AWS sells very cheaply (up to about 90% off), but AWS can take it back with short notice when it needs the capacity.
- **SSH (Secure Shell)** — A safe way to log in to a remote Linux server from your own computer over the internet, using a key pair.
- **Virtualization** — Software that divides one big physical server into many smaller virtual servers, so each customer gets their own separate machine on shared hardware.

## Week 1 at a Glance

| Video | Main idea | Remember this |
| --- | --- | --- |
| 1. Course and Instructor | Welcome and why cloud matters | Cloud = rent, don't buy; pay only for what you use. |
| 2. Cloud Computing Part I | What a server is, what cloud is, NIST characteristics | On-demand, pay-as-you-go, over the internet. |
| 3. Cloud Computing Part II | Six benefits of cloud | Cost, scalability, reliability, agility, global reach, security. |
| 4. AWS Overview | AWS history and market position | AWS started in 2006; largest cloud provider. |
| 5. Service Models Part I | IaaS and PaaS, the technology stack | Provider manages the bottom of the stack; you manage the top. |
| 6. Service Models Part II | SaaS, and IaaS vs PaaS vs SaaS | SaaS = just use the software; IaaS = most control, most work. |
| 7. Deployment Models | Public, private, hybrid, multi-cloud, community | Choose by control, cost and rules — hybrid mixes both worlds. |
| 8. Global Infrastructure I | Regions and Availability Zones | A Region has several AZs; use the Region nearest your users. |
| 9. Global Infrastructure II | Local Zones, Wavelength Zones, Edge Locations | Edge Locations bring content close to users for speed. |
| 10. Free Tier and Setup | Free Tier and creating an AWS account | New account, card needed, stay inside free limits. |
| 11. Shared Responsibility | Who secures what | AWS secures the cloud; you secure what is in the cloud. |
| 12. Console Navigation | Finding your way around the AWS console | Search bar, services menu, region selector, billing dashboard. |
| 13. Career in Cloud I | Cloud jobs and freelancing | Learn AWS deeply, build projects, then apply or freelance. |
| 14. Introduction to EC2 | What EC2 is | EC2 = virtual servers in the cloud, launched in minutes. |
| 15. EC2 Types Part I | Instance families | Match the family to the job: general, compute, memory, storage. |
| 16. EC2 Types Part II | Choosing the right type, storage optimized | Bigger is not always better — right-size for the workload. |
| 17. Pricing Part I | On-Demand, Reserved, Spot | On-Demand = flexible; Reserved = cheap for steady use; Spot = cheapest, can be taken back. |
| 18. Pricing Part II | Savings Plans and cost comparison | A 1- or 3-year promise can cut the bill by up to 72%. |
| 19. Security Groups I | Security groups as virtual firewalls | Only the traffic you allow can reach your instance. |
| 20. Security Groups II | Stateful rules, NACLs in brief | Security groups are stateful; NACLs are stateless. |
| 21. Key Pairs | SSH keys and logging in | Keep the .pem file safe — it is the only key to your instance. |
| 22. EC2 Lifecycle | Stop, start, reboot, hibernate, terminate | Stop keeps the disk; terminate deletes the instance for good. |
| 23. Launching Linux EC2 | Launching an Amazon Linux instance | Choose AMI, type, key pair, security group — then launch. |
| 24. Linux Part I | What Linux is, distributions, basic commands | Most cloud servers run Linux; learn the command line. |
| 25. Linux Part II | Users, permissions, system admin | chmod and chown control who can read, write and run a file. |
| 26. Connecting EC2 | SSH in, update, configure, install Nginx | Connect with ssh -i, update packages, then install and run your app. |
| 27. Amazon Machine Images | AMIs: types, sharing, copying | AMI = a stamp of a configured server; AMIs are regional, copy them to use elsewhere. |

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
