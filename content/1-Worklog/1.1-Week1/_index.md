---
title: "Week 1 Worklog"
date: 2026-10-12
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* Meet the team and the mentors, and understand how the internship works.
* Get a working AWS account with MFA, IAM users and a budget alarm, so we cannot get a surprise bill.
* Learn the core ideas: Regions, Availability Zones, VPC, IAM, and what "container on AWS" really means.
* Throw ideas around with the team and agree on one project to build for the next eight weeks.

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - First meeting with the mentors and the other four members (Thuận, Đào, Hào, Nhi). <br> - Go through the internship rules, the schedule up to 05/12 and how we report progress. <br> - Create the shared group chat and the team repository. | 12/10/2026 | 12/10/2026 | [FCJ - Explore AWS Services](https://cloudjourney.awsstudygroup.com/1-explore/) |
| 3 | - Create my AWS account, turn on MFA for the root user and make an admin IAM user for daily work. <br> - Set up AWS Budgets and a billing alarm. <br> - Read about Regions and Availability Zones. | 13/10/2026 | 13/10/2026 | [Create Your First AWS Account](https://000001.awsstudygroup.com/) |
| 4 | - Learn the basics of VPC: subnets, route tables, internet gateway, NAT gateway. <br> - Click through a first VPC in the console to see how the pieces connect. | 14/10/2026 | 14/10/2026 | [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| 5 | - Learn IAM properly: users, roles, policies, and why a role is better than an access key. <br> - Each member writes down two or three project ideas. | 15/10/2026 | 15/10/2026 | [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| 6 | - Team brainstorm: compare the ideas by "can we finish it in eight weeks" and "does it use enough AWS services". <br> - Agree on a ride-hailing platform and name it RideNow. <br> - Agree that I will lead the project and own the cloud side. | 16/10/2026 | 16/10/2026 | |

### Week 1 Achievements:

&emsp;◉ Monday:
<br>&emsp;&emsp;○ Met the mentors and the other four members for the first time. We went through the rules and the schedule up to 5 December, and agreed how we would report progress each week.
<br>&emsp;&emsp;○ Created the group chat and the team repository, so from day one everything lived in one place.

&emsp;◉ Tuesday:
<br>&emsp;&emsp;○ Made my AWS account, turned on MFA for the root user and created an admin IAM user for daily work, so I never log in as root again.
<br>&emsp;&emsp;○ Set up a budget and a billing alarm before touching any other service. Reading about Regions and Availability Zones that afternoon was much easier with the account already in front of me.

&emsp;◉ Wednesday:
<br>&emsp;&emsp;○ VPC was confusing at first: subnets, route tables, internet gateway, NAT gateway. It only made sense after I drew it on paper and then built a small one by hand in the console.

&emsp;◉ Thursday:
<br>&emsp;&emsp;○ Went through IAM users, roles and policies. The main lesson was why a role is safer than an access key. We never put keys in code, and that later shaped how the whole project handles credentials.
<br>&emsp;&emsp;○ Everyone also wrote down two or three project ideas for the next day.

&emsp;◉ Friday:
<br>&emsp;&emsp;○ We compared the ideas by two questions: can we finish it in eight weeks, and does it use enough AWS services. The team chose a ride-hailing platform and called it RideNow, because it needs many services talking to each other.
<br>&emsp;&emsp;○ I took the lead role and the cloud side. It felt a bit scary, so I wrote down what I needed to decide next week.