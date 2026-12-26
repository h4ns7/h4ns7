![Diego Müller — Data Analyst and Cybersecurity student](./assets/diego-muller.svg)

I'm a data analyst studying **Cyber Offensive and Red Team Operations** at Impacta. I use Python and SQL to explore security questions, especially how to tell routine account activity from an access attempt worth investigating.

## What I'm building

### SentinelIAM · Identity and access management

A local Python lab where I build access controls and study the events they produce.

**One question behind the project:** What happens to an open session when an administrator suspends an account?

I used two independent test clients to simulate separate browser sessions. Suspending the account revoked its sessions, and reactivating it still required a fresh login. I added an automated test to check that behavior after code changes.

| Area | What I worked on |
| --- | --- |
| Identity | Role-based permissions, session revocation and two-factor authentication |
| Analytics | Comparing login times against each account’s previous 14 days of activity |
| Investigation | Grouping related events and showing why each one adds to a review score |

**Built with** Python · FastAPI · SQLAlchemy · SQLite · Pytest

## What I'm exploring next

How often does an unusual login time flag a legitimate change in someone's routine? I'm interested in measuring false positives and making alerts more useful to the person reviewing them.

[Explore my repositories →](https://github.com/h4ns7?tab=repositories)
