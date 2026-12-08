---
title: "Sharing and Feedback"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### Overall Evaluation

**1. Working Environment**

Working on RideNow gave me a reason to learn AWS with a clear goal. Our team of five chose a ride-hailing system, and I took responsibility for the cloud side while the others worked on the services. Having one real project made each AWS service feel necessary instead of abstract. We had to agree on how the seven services would communicate before deploying them, and that discussion in weeks 2 and 3 was one of the most useful parts of the internship.

**2. Support from Mentor / Team Admin**

The learning roadmap gave me a starting point, and the weekly mentor check-ins gave me a chance to review the plan. One example: in week 2 the mentor asked us to think about cost early, and that advice stayed with me until the final bill check. I still needed to read AWS documentation and work through the details myself, especially when setting up services I had not used before, such as EKS add-ons and IAM roles for service accounts.

**3. Relevance of the Work to My Academic Background**

RideNow connected backend and database concepts from university with deployment on AWS. It made me think beyond whether an API works locally: the services also need images, networking, database access, secrets and permissions when they run on EKS. Designing one database per service and deciding between HTTP calls and events also used ideas from my classes, but in a much more practical way.

**4. Learning and Skill Development Opportunities**

My first CloudFormation template failed three times because of a missing dependency and a wrong policy ARN. Reading the stack events helped me find the problems, and I kept that habit afterwards. Getting the cluster running on Fargate showed me how much configuration sits between an application and a working deployment, for example the DNS service that stayed Pending until I patched it. I also learned a lot by writing: turning my templates into guides forced me to understand each step well enough to explain it.

**5. Company Culture and Team Spirit**

The team worked on different parts of RideNow, so we needed shared conventions. Agreeing on branch rules, resource names and service contracts made it easier to connect the work and explain it in the workshop. In the last weeks, teammates wrote their own workshop pages and I reviewed them, which showed me how much easier teamwork is when everyone knows what they own. As lead, I still found it hard to keep the timeline realistic.

**6. Internship Policy and Benefits**

The AWS learning materials and the project gave me a chance to practice with services instead of only reading about them. The events we joined, such as the FCAJ Community Day and the Student Community Day, also added a lot beyond the project. I learned to pay attention to cost: for example, I had underestimated the hourly cost of a NAT gateway, so I wrote teardown notes early and deleted everything at the end.

### Personal Reflections After the Internship

Planning was the part I struggled with most. My timeline was not always realistic, and that affected the flow of the work. Next time, I want to break tasks into smaller pieces, leave room for unexpected problems and check progress with the team more often.

I also learned that leading is mostly about making things easy for others: contracts, naming rules and written guides let my teammates work without waiting for me. That is a skill I did not expect to practice this much.

I think more examples of project milestones and progress tracking would help new team leads. More discussion of architecture choices and common deployment problems, for example things like teardown order or IAM role order, would also help learners connect the lessons to their projects.

I want to keep learning about DevOps and backend development. In particular, I want to get more comfortable deploying and operating services, while also improving how I plan work with a team.

Thank you to the mentors, the organizing team and my teammates for their help throughout the bootcamp.
