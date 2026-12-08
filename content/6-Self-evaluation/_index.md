---
title: "Self-Assessment"
date: 2026-11-30
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During the First Cloud AI Journey Workforce Bootcamp, I led a team of five on RideNow, a ride-hailing project. In the first weeks I wrote the requirements with the team, split the system into seven services and helped choose the AWS services. Then I set up the repository, the API contracts and events, and the local Docker Compose environment, so everyone could build in parallel. On the cloud side I built the network, ECR, the databases, the messaging layer, the EKS cluster on Fargate, and the CloudFront hosting, mostly with CloudFormation. At the end I turned all of it into step-by-step console guides, split them between my teammates, and reviewed their pages for the workshop.

Before this I had only used AWS from the console, one service at a time. Now I can read a template, explain why a service is in the architecture, and tell what it costs when it is left running. I also got used to debugging in a calmer way: reading the stack events or the pod status first, instead of guessing. Being the lead taught me a different lesson: the work is not done until someone else can pick it up without asking me.

Looking back, I am happiest that the whole environment can be deleted and rebuilt from the written steps, and that the final bill matched my estimate. I rated myself on the criteria below.

| No. | Criteria                            | Description                                                                                      | Good | Fair | Average |
| --- | ----------------------------------- | ------------------------------------------------------------------------------------------------ | ---- | ---- | ------- |
| 1   | **Professional knowledge & skills** | Understanding of the field, applying knowledge in practice, proficiency with tools, work quality | ☐    | ✅    | ☐       |
| 2   | **Ability to learn**                | Ability to absorb new knowledge and learn quickly                                                | ✅    | ☐    | ☐       |
| 3   | **Proactiveness**                   | Taking initiative, seeking out tasks without waiting for instructions                            | ✅    | ☐    | ☐       |
| 4   | **Sense of responsibility**         | Completing tasks on time and ensuring quality                                                    | ✅    | ☐    | ☐       |
| 5   | **Discipline**                      | Adhering to schedules, rules, and work processes                                                 | ☐    | ✅    | ☐       |
| 6   | **Progressive mindset**             | Willingness to receive feedback and improve oneself                                              | ✅    | ☐    | ☐       |
| 7   | **Communication**                   | Presenting ideas and reporting work clearly                                                      | ☐    | ✅    | ☐       |
| 8   | **Teamwork**                        | Working effectively with colleagues and participating in teams                                   | ✅    | ☐    | ☐       |
| 9   | **Professional conduct**            | Respecting colleagues, partners, and the work environment                                        | ✅    | ☐    | ☐       |
| 10  | **Problem-solving skills**          | Identifying problems, proposing solutions, and showing creativity                                | ☐    | ✅    | ☐       |
| 11  | **Contribution to project/team**    | Work effectiveness, innovative ideas, recognition from the team                                  | ✅    | ☐    | ☐       |
| 12  | **Overall**                         | General evaluation of the entire internship period                                               | ☐    | ✅    | ☐       |

### Needs Improvement

* Planning and timelines were difficult for me, and the work did not always flow smoothly. My first requirement list was far too big, I underestimated the cost of the NAT gateway, and some tasks such as the EKS DNS problem took half a day longer than planned. Next time, I want to break the work into smaller tasks, allow more time for unexpected problems, and check progress with the team more often.
* I also want to communicate changes to the plan earlier, so the team can adjust together.
* My discipline was only fair. I sometimes jumped to the next task before writing down what I had just done, and I had to go back and recover the steps later. I want to write notes as I go.
