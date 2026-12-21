# Business Solution Analysis & Data Strategy

![Business Solution Analysis & Data Strategy Picture](https://brillyarma.github.io/assets/img/executive-interaction-date-filter-crop.png)

> I sat between business users and Telkomsel's IT team. I listened to the problem, turned it into wireframes and business requirement documents (BRDs), and followed the work through to production.
 
| At a glance  | Details |
|--------------|---------|
| **Role:**    | Technical Liaison |
| **Period:**  | 2020-2022         |
| **Type:**    | Business analysis |
| **Context:** | Internal work at Telkomsel |
| **Team:**    | Me, with business users, Telkomsel's IT team, and reviewers (a GM and a VP) |
 
![Balsamiq](https://img.shields.io/badge/Balsamiq_Wireframe-555555?style=flat) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white) ![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=flat&logo=apachehadoop&logoColor=black) ![Oracle](https://img.shields.io/badge/Oracle_Database-F80000?style=flat&logo=oracle&logoColor=white) ![BRD](https://img.shields.io/badge/BRD-555555?style=flat)
 
> 🔒 **Confidentiality note:** This is internal Telkomsel work, so it is described at process level. No BRD content, metrics, business figures or system details are shown.

## Results
 
- **4+ BRDs** written for dashboards and internal tools. Each one went to a GM and a VP for review before being handed to the IT team to build.
- **The people who used the dashboards said they helped.** They told me they were happy, because it made their work easier and their analysis faster, and they thanked me for it.
- **A database migration planned at about five working days.** I mapped the Oracle databases and tables still in active use, so they could be moved to Hadoop in priority order.

## The problem
 
Business users know their problem, but not the technology. The IT team knows the technology, but not the business process. Requests got lost in the gap between the two.
 
One example: a team that analyzed data had to download it from the database, which was slow and sometimes dropped the session. Then they wrote long queries, where a typo in a date or a category could quietly give wrong results. After that they built the same charts again, over and over.

## The solution
 
As technical liaison, I was the person in the middle. I met the business user, sketched a solution as a wireframe, and agreed it with them. Then I discussed it with the IT team in technical terms and wrote the BRD for review. While IT built it, I followed up on progress and tested the result against the request.
 
For the example above, I proposed a dashboard built in Tableau, where the team could filter the data and download it themselves.
 
**What I produced**
 
- Business requirement documents (BRDs) for dashboards and internal tools.
- Presentations and wireframes in plain language for business users.
- Technical notes for IT: which tables to use, and when the data-transfer jobs run.
- Follow-up, monitoring and testing while IT was building.
- A map of the active databases and tables for the Oracle to Hadoop migration.

## How it works
 
```mermaid
flowchart LR
    subgraph PL["Planning"]
        A["Listen to the<br/>business user"] --> B["Wireframe, then<br/>confirm with them"]
        B --> C["Time estimate<br/>for the user"]
        C --> D["Technical meeting<br/>with IT"]
        D --> E["BRD reviewed by<br/>a GM and a VP"]
    end
    subgraph DT["Development and testing"]
        F["IT builds"] --> G["Follow up on progress<br/>and test against the request"]
    end
    subgraph PR["Production"]
        H["Handed over to the<br/>business user"] --> I["Fixes, or a new request<br/>for new ideas"]
    end
    E --> F
    G --> H
```
**Planning.** In the same week I heard an idea, I turned it into a presentation and a wireframe and went back to the business user to check it matched what they wanted. Only then did I take it to IT to talk about whether it could be built, what the challenges were and how long it would take.
 
**Development and testing.** The IT team builds it. I monitor progress, follow up on any problems, and test the result against the request without the business user present. A common challenge at this stage is that users change their request or add new ones.
 
**Production.** I hand it over to the business users. If there is an error in the data or the application, it gets fixed. A new idea becomes a new request.

## Who did what
 
| Who | What they did |
|---|---|
| Business users | Brought the problem, and decided whether the proposed solution fit |
| Me, as technical liaison | Heard the problem and wrote documents, presentations and wireframes, in plain language for business users and in technical terms for IT. Followed up and tested while IT built. |
| Telkomsel's IT team | Built the solutions, and judged what was possible, how hard it was and how long it would take |
| Reviewers (a GM and a VP) | Checked that the request was followed up and fit the company's goals (OKRs) |

## Key decisions
 
| Decision | Why |
|---|---|
| **A wireframe in the same week** | People react best to something they can see. Agreeing on a picture first means IT's time isn't spent on the wrong thing. |
| **Two conversations, two languages** | Business users hear plain language. The IT team hears the technical details, such as which tables to use and when data-transfer jobs run. |
| **No time estimate until the solution is agreed** | Once the business user approves the wireframe, I give them an estimate, so the number is about the right solution. |
| **Honest about technical limits** | When a technical problem comes up, I explain it plainly to the business user and bring a solution or an alternative they can accept. |
| **Flexible about the tool** | A dashboard could be built in Tableau or as a website. I suggest what fits, and follow what IT and the business user decide. |

## Data migration: Oracle to Hadoop
 
The databases and tables still in use on Oracle had to move to Hadoop. I mapped which ones were actively used and set them as the first priority, then passed the list to the IT team with an estimate of about five working days. As each table became ready, I checked that its data was in Hadoop and matched, under conditions I had agreed with IT.

## Challenges and lessons
 
**Changes while it's being built.** A business user would sometimes want to remove or add a feature while IT was already working. Since I stood in the middle, I looked at IT's progress first. If the work was more than 80% done, I asked the user to let it finish as planned, and prepared a new BRD for the changes. I also asked IT to finish about three days ahead of the target: two days for them, and one day for me to test.
 
**Saying what can't be done.** Technical problems sometimes meant a request couldn't be built the way it was asked. I explained that honestly to the business user in non-technical language, with a solution or suggestion they could accept, instead of leaving them with just a "no".

## Evidence
 
These are wireframes I drew for BRDs. They use sample data, and internal names are removed. They are the kind of picture I showed business users in the same week as the first meeting.
 
| ![Executive summary wireframe](img/bsads-1-executive.png) | ![Postpaid consumer wireframe](img/bsads-2-postpaid.png) |
|---|---|
| *An executive summary dashboard: key figures, traffic by channel and a date range filter* | *A postpaid consumer dashboard: filters, monthly targets, and revenue target against achievement, nationally and by area* |
| ![Service performance wireframe](./img/bsads-3-service-va.png) | ![Repository wireframe](./img/bsads-4-repository.png)  |
| *A service performance page: the top intents and sessions of a virtual assistant, by channel* | *A repository page: filter the data, then view it or download it as Excel or CSV* |

## Where this fits
 
The same way of working suits any team where business and IT need a translator: dashboards and reporting projects, internal tools, and data migrations.

## Need something similar?
 
I build web applications and automation workflows that fit how your team or business actually works. Available for remote freelance work (GMT+7).
 
📬 `brilly.arma@gmail.com`
 
🌐 [Portfolio website](https://brillyarma.github.io/) · [← Back to all projects](../README.md)
