---
title: "Week 2 Worklog"
date: 2026-10-19
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Turn the RideNow idea into written requirements the whole team agrees on.
* Decide the service boundaries and which data each service owns.
* Sketch a first architecture on AWS and choose how the services will run.
* Split the work between the five of us.

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Write the first list of what riders, drivers and admins need to do. <br> - Cut it down to a version we can build in the time we have. | 19/10/2026 | 19/10/2026 | |
| 3 | - Split the system into seven services: user, driver, trip, payment, matching, notification and a realtime gateway. <br> - Decide that each service owns its own database. | 20/10/2026 | 20/10/2026 | [Microservices on AWS](https://docs.aws.amazon.com/whitepapers/latest/microservices-on-aws/microservices-on-aws.html) |
| 4 | - Work out which calls must be synchronous HTTP and which things should be events. <br> - Write the simple rule we use for it and the list of events. | 21/10/2026 | 21/10/2026 | [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) <br> [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 5 | - Compare ways to run containers (EC2, Fargate, EKS) and pick EKS on Fargate. <br> - Draw the first architecture diagram with VPC, private subnets, RDS, a cache and a load balancer. | 22/10/2026 | 22/10/2026 | [Amazon EKS on AWS Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) |
| 6 | - Split the work: teammates build the services, and I take the cloud side and lead. <br> - Write the plan for the eight weeks and review it with the mentor. | 23/10/2026 | 23/10/2026 | |

### Week 2 Achievements:

&emsp;◉ Monday:
<br>&emsp;&emsp;○ Wrote down what riders, drivers and admins need to do. The first list was far too big for eight weeks, and cutting features was harder than writing them.
<br>&emsp;&emsp;○ We ended the day with a smaller version we could actually build.

&emsp;◉ Tuesday:
<br>&emsp;&emsp;○ Split the system into seven services: user, driver, trip, payment, matching, notification and a realtime gateway. Each one owns its own database.
<br>&emsp;&emsp;○ Seven services sounded like a lot for five people, but each one stays small.

&emsp;◉ Wednesday:
<br>&emsp;&emsp;○ Sorted out which calls need a direct HTTP response and which things should be events. The rule everyone can remember: if the caller needs the answer to continue, call over HTTP. If something just happened and others can react later, publish an event.
<br>&emsp;&emsp;○ Wrote the list of events so nobody had to guess.

&emsp;◉ Thursday:
<br>&emsp;&emsp;○ Compared EC2, Fargate and EKS, and chose EKS on Fargate so nobody has to patch servers. I drew the first architecture diagram with the VPC, private subnets, RDS, a cache and a load balancer.
<br>&emsp;&emsp;○ I knew EKS would be the hardest part for me, but also the part I would learn the most from.

&emsp;◉ Friday:
<br>&emsp;&emsp;○ Teammates took the services, and I took the cloud side and the lead. I wrote the eight-week plan and reviewed it with the mentor.
<br>&emsp;&emsp;○ The mentor asked us to think about cost early, so I added it to my list.