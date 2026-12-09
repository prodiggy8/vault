---
tags: [cs-learn, autolab, aws, integrations]
date: 2026-12-09
status: research
---

# CS Learn - Autolab

Cost estimate for self-hosting Autolab on AWS for programming exercises. Builds on the 12/2 PDF "Autolab on AWS for CS Learn: cost estimate" and Autolab's docs. Trello card: "Autolab: own AWS instance (cost, plan, sit-down with Iliano)".

## What gets deployed

- Autolab (Rails web app), Tango (autograding service, Python), MySQL, Redis (Tango's job queue), nginx + certbot. The official Docker Compose setup runs all five on one host.
- The only stated requirement: at least 2 GB RAM (for installing the sassc gem). The docs give no CPU, disk or instance sizes.
- Tango can run jobs in local Docker containers (`localDocker`, the docs' recommendation), in Docker on other hosts (`distDocker`), or one EC2 machine per job (`ec2SSH`; default t2.micro, 16 running at most).
- CMU's AWS path (beta) is a CloudFormation template that launches one EC2 instance. The AWS install page stops after step 2.
- The docs are dated: Ubuntu 18.04 grading image, MySQL 8.0.22, Rails 5.2.

## Load

10 to 20 graded jobs per active learner per month, about one minute of one core each.

- Spring, 1-2K learners: 15-30K jobs, about 250-500 core-hours a month. Under one core on average, peaks of about 4-7 jobs at once. One c7i.xlarge is enough.
- Scale, 10K learners: about 2,500 core-hours a month.

Workers are sized for bursts, not volume. ML-training or long-test-suite autograders change this; flag them per course.

## Monthly cost

us-east-1, on-demand list prices, 730 hours/month. Prices are from the 12/2 PDF and match AWS list prices as far as I know; not checked live. Confirm in the AWS Pricing Calculator.

| | Pilot: a few courses, a few hundred learners | Spring: 5 courses, 1-2K active | Scale: 20 courses, 10K+ active |
|---|---|---|---|
| Web app (Rails, nginx) | t3.medium, $30 (MySQL and Redis on the same box) | m7i.large or t3.large, $61-74 | 2x m7i.large + load balancer, $172+ |
| Grading workers | Separate t3.medium, $30 | c7i.xlarge, $130 | 2x c7i.2xlarge, $521, + Spot burst $100-300 |
| MySQL | On the box, $0 | RDS db.t4g.small, $30 | RDS db.m7g.large, $145 (one zone) to $290 (two zones) |
| Redis | On the box, $0 | On the box or ElastiCache, $0-12 | ElastiCache, $23 |
| Disk, S3, snapshots | $12 | $30-35 | $70-100 |
| Data out | $0 | $0-35 | $80-260 (likely overestimated) |
| IP addresses, logs, email | $8 | $10-25 | $20-50 |
| Monthly | ~$80 | ~$250-400 | ~$1,100-1,750 |
| Yearly | ~$1K | ~$3-4.8K | ~$13-21K |
| With a 1-year Savings Plan and Spot workers | ~$60 | ~$180-300 | ~$800-1,200 |

Excludes staff time. AWS credits or a CMU enterprise AWS account could cover most of the pilot and spring tiers.

## Changes from the 12/2 PDF

- Grading on its own machine from day one (+$30/month in the pilot). The PDF runs learner code in Docker on the same box as Rails and MySQL, and Docker Compose mounts the host's Docker socket into Tango. On a public site where anyone can submit code, a container escape there reaches the database and every account. A t3.small ($15) works if jobs are light.
- Data out is probably too high. Autolab sends small files (handouts, submissions, feedback), and videos are on YouTube. Plan on the low end until a course proves otherwise.

## Costs the PDF leaves out

- NAT gateway: about $33/month plus $0.045/GB if workers sit in a private subnet. Avoid it with a public subnet and no inbound access, or no internet for workers at all (better sandboxing too).
- Email: about $0 with Amazon SES ($0.10 per 1,000). Only needed if learners have their own Autolab passwords.
- Chip architecture: the web app can run on Graviton (ARM), about 20% cheaper. Keep grading workers on x86, since autograder images and some course binaries (18-213's labs) expect x86-64.
- Staff time: likely the biggest real cost. Self-hosting means our team patches Rails and Ubuntu and handles backups and upgrades.

## One EC2 machine per job (ec2SSH)

Cheaper at low volume: about $50/month for 150K two-minute jobs on t3.micro, billed per second with a 60-second minimum. But every submission waits for a machine to boot, and the default caps it at 16 running machines.

## The API (bigger issue than cost)

From the API docs:

- OAuth2, per user only. Every token acts on behalf of one Autolab user. No service account for server-to-server use.
- Submitting needs the `user_submit` scope, so only the learner's own token can submit their work.
- `instructor_all` can enroll users (`course_user_data`) and read or update scores, but cannot submit for a learner.
- An Autolab admin registers each API app (on our own instance, us).
- Endpoints live under `/api/v1/`. Submit: `POST /courses/{course}/assessments/{assessment}/submit`. Grades: `GET .../submissions` and `.../feedback`. Instructor: `GET .../scores`.
- No rate limits documented, except device-flow polling (once every 5 s).

So for CS Learn to submit code to Autolab, either every learner needs an Autolab account and authorizes our app once, or learners use Autolab directly (LTI or a link) and we only read scores back. This decides whether Autolab fits at all.

## Open questions for Iliano's team

1. What does 18-213's instance run on (instance types, RDS or MySQL on the box, number of Tango workers), and what is its monthly AWS bill?
2. Which deploy scripts do they use: the CloudFormation templates (`add-aws-files` branch) or something newer? Can we have them?
3. Tango mode: local Docker, a separate Docker worker pool, or one EC2 machine per job? How do they handle deadline bursts?
4. Can we run under a CMU AWS account (enterprise discount, possibly waived data-out charges, central billing)?
5. Accounts for learners without an Andrew ID: local sign-up, OAuth, or LTI 1.3 from our platform? And how grade passback works given the per-user API.
6. Upgrades and backups: how often do they release, and who patches a self-hosted instance?

Still owed: the cost of running Gradescope-style autograders on the P4L autograder instead (Uttansh's card with Arush). That could make the whole decision moot.

## Sources

- [Autolab API overview](https://docs.autolabproject.com/api-overview/)
- [API interface](https://docs.autolabproject.com/api-interface/)
- [Installation overview](https://docs.autolabproject.com/installation/overview/)
- [Docker Compose install](https://docs.autolabproject.com/installation/docker-compose/)
- [Tango setup](https://docs.autolabproject.com/installation/tango/)
- [AWS install (beta)](https://docs.autolabproject.com/installation/aws/)
- 12/2 PDF: `~/Downloads/Autolab on AWS_ cost estimate (2026-12-02) (1).pdf`
