# Yatin Taluja

I run infrastructure for software companies. I have done it for 11 years at two startups, SocialCops and Atlan. I was a founding member of both.

At Atlan I joined as an engineer and left as Director of Engineering. I started the SRE function on day one and built the team from zero to a peak of 50, across SRE and infrastructure, security and IT.

## What we ran at Atlan

- 600+ Kubernetes clusters across nearly 20 regions on AWS, Azure and GCP.
- Multi-tenant deployments where customer tenants share no data.
- 99.99% uptime in the best years. We started at 99.5%.
- 24x7 operations with an on-call rotation of 5 to 8 engineers. Critical issues were resolved within 10 minutes.
- Observability on VictoriaMetrics and ClickHouse, at 4 to 5 PB. One Prometheus per customer became one central setup.

## What I built

- The CI/CD platform, from scratch on GitHub. It ran 4 to 5 automated deploys a day with no human in the loop. A release reached customers within 10 minutes of a Git commit.
- An internal developer platform and a tenant management product. Both have a UI to deploy, scale and remove tenants and to set custom configuration per customer.
- Multi-tenancy with vCluster, and a move from Terraform to Crossplane for infrastructure releases.
- Customer deployments with Replicated. 30 customers ran the product in their own cloud, and the product was ready in about an hour.
- A fully automated transfer of petabytes of data from AWS S3 to Google Cloud Storage. It took a week. The application switch took seconds.
- Disaster recovery, backups, restore tests and failover drills.

## Security and cost

SOC2 came when Atlan had one customer. We also delivered ISO 27001 and GDPR, and a Zero Trust setup with Splunk, Wiz and JumpCloud.

We cut about $3M a year from a $12M cloud bill. The saving held as the bill grew to about $15M. The levers were rightsizing, Karpenter, vertical and horizontal scaling, removing services and cloud commitments.

## What I am working on

AIOps for infrastructure. That covers automation for CI/CD and deployments, and an AI SRE that tracks and resolves issues. I first built it on an LLM and later moved it to incident.io's feature to debug and suggest fixes. It is still in progress.

I have been on a career break since November 2025. I write about cloud and AI infrastructure costs and about working in startups.

I have used Kubernetes since 2015.

## Elsewhere

- LinkedIn: https://www.linkedin.com/in/yatintaluja
