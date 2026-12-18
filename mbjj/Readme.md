# MBJJ (Merdeka Belajar Jarak Jauh) Data System

![MBJJ Picture](https://github.com/BrillyArMa/BrillyArMa.github.io/blob/bb9a9ddcf00bf5f6427494995e8f4cfba34f71c2/assets/img/mbjj.jpg)
 
> Telkomsel's free internet quota program for remote learning during COVID-19. I built the database, the hourly data load and the lookup menu that let customer service check whether a customer is on the list.
 
| At a glance | Details |
|-----------|-----------|
| **Role:** | Developer | 
| **Period:** | 2020-2022 |
| **Type:** | Web application and database |
| **Context:** | Internal system at Telkomsel |
| **Team:** | Me, with Telkomsel's IT team and the customer service team |
 
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white) ![Oracle Database](https://img.shields.io/badge/Oracle_Database-F80000?style=flat&logo=oracle&logoColor=white) ![Cron job](https://img.shields.io/badge/Cron_job-555555?style=flat)
 
> 🔒 **Confidentiality note:** This is an internal Telkomsel system, so it is described at process level. No data, screenshots or system details are shown, and the diagram is redrawn.
 
> ℹ️ **Status:** The free quota program has ended, so as far as I know this tool is no longer in use.

## Results
 
- **In daily use by customer service.** From 2020 to 2022, while I was at Telkomsel, customer service agents used it whenever a customer came in saying they hadn't received the free quota.
- **Two data sources, loaded automatically.** Data from Kemendikbud and Dukcapil, filtered by Telkomsel's IT team, reached the database every hour without anyone loading it by hand.
- **One phone number is all an agent types.** No database knowledge or queries are needed to check a customer.

## The problem
 
During the pandemic, Telkomsel gave free internet quota to students, teachers, university students and lecturers across Indonesia, to support learning from home. Who qualified depended on lists built from government data.
 
When someone who should have received the quota said they hadn't, customer service needed to know whether that person was on the list. Checking meant opening the database and knowing how to query it, which is not what customer service staff are there to do.

## The solution
 
The data came from two government sources. Kemendikbud provided data on schools, students and teachers, and Dukcapil provided population data for people who were students or teachers. Telkomsel's IT team filtered it down to Telkomsel customers and worked out who qualified for the free quota. My part started from there.
 
I built the Oracle database, and a cron job that loads the filtered data into its tables automatically every hour. Then I designed and built a new menu in a web application that customer service already used. An agent types the customer's phone number (MSISDN) and the result appears. If the number isn't on the list, the agent escalates to the IT team so the customer can be added.
 
The free quota program has since ended, and as far as I know the tool is no longer used.
 
**What it handles**
 
- Automatic hourly loading of the filtered data into an Oracle database
- A lookup menu inside the web application that customer service already knew
- Phone numbers typed in either format, starting with 0 or with the country code 62
- A clear next step when a number is not found: escalate to IT

## How it works
 
```mermaid
flowchart LR
    K["Kemendikbud<br/>school, student and teacher data"] --> IT["Telkomsel IT team<br/>keeps Telkomsel customers<br/>and checks eligibility"]
    D["Dukcapil<br/>population data"] --> IT
    IT --> CJ["Cron job<br/>(runs every hour)"]
    CJ --> DB[("Oracle database")]
    CS["Customer service agent"] -->|"types the phone number"| MENU["New menu in the<br/>existing web application"]
    MENU -->|"looks up"| DB
    MENU -->|"not found"| IT
```

## Who did what
 
| Who | What they did |
|---|---|
| Telkomsel's IT team | Received the data from Kemendikbud and Dukcapil, kept only Telkomsel customers, and worked out who qualified for the free quota |
| Me, as developer | Built the Oracle database, the hourly cron job that fills it, and the new lookup menu. The web application itself already existed and was not mine. |
| Customer service agents | Used the menu to check customers, and escalated to IT when a number was not found |

## Key decisions
 
| Decision | Why |
|---|---|
| **A menu in a tool agents already used** | Agents didn't have to learn or switch to another application. |
| **Look up by phone number, not by query** | Anyone on the customer service team can answer a customer in moments, without technical skills. |
| **Only filtered data enters the database** | The IT team filters the government data first, so the database only holds the Telkomsel customers who matter for this program. |
| **Load every hour** | The data is large and the time to load it varied. An hour was a safe window for a load to finish completely. |
| **Not found means escalate** | If a number isn't on the list, the agent has a clear next step: escalate to IT so the customer can be added. |

## Challenges and lessons
 
**Making sure the load really finishes, into the right tables.** The volume of data was large, and loading time was unpredictable. The cron job had to run to the end without errors in its log and fill the correct tables. An hourly schedule gave it a safe margin, and I checked the logs to confirm each run finished.
 
**Phone numbers typed in different ways.** Agents typed the number as `0812...` or as `62812...`, depending on habit. The lookup had to give the same answer either way, so I handled both formats.

## Evidence
 
This is an internal system built around personal data, so no screenshots are shown.

## Where this fits
 
The same approach suits any support team that needs to check a list quickly, such as eligibility checks, memberships, subsidies or loyalty programs, and any setup where a partner sends data that has to be loaded into a database on a schedule.

## Need something similar?
 
I build web applications and automation workflows that fit how your team or business actually works. Available for remote freelance work (GMT+7).
 
📬 `brilly.arma@gmail.com`
 
🌐 [Portfolio website](https://brillyarma.github.io/) · [← Back to all projects](../README.md)
