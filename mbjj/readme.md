# MBJJ (Merdeka Belajar Jarak Jauh) Data System
 
> Telkomsel's free internet quota program for remote learning during COVID-19. I built the database, the hourly data load and the lookup menu that let customer service check whether a customer is on the list.
 
**Role:** Developer · **Period:** 2020-2022 · **Type:** Web application and database · **Context:** Internal system at Telkomsel · **Team:** Me, with Telkomsel's IT team and the customer service team, working remotely over video calls
 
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
