# RAISA: Reporting & Analysis Integrated System for Area

![RAISA Picture](https://github.com/BrillyArMa/BrillyArMa.github.io/blob/b8ba8169f1a75975eca14a849e38dbaa73739185/assets/img/raisa.png)

> A web app that replaced Google Forms and spreadsheets for GraPARI, Telkomsel's customer service outlets. Outlets report once, in one place, and the numbers are calculated for them.

| At a glance | Details |
|---|---|
| **Role** | Developer |
| **Period** | 2020-2022 |
| **Type** | Web application |
| **Context** | Internal system at Telkomsel |
| **Team** | Me, with business process analysts and a testing team |
 
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-EF4223?style=flat&logo=codeigniter&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) ![VPN access](https://img.shields.io/badge/VPN_access-555555?style=flat) ![OLTP application](https://img.shields.io/badge/OLTP_application-555555?style=flat)
 
> 🔒 **Confidentiality note:** This is an internal Telkomsel system, so it is described at process level. No data, screenshots or system details are shown, and the diagrams are redrawn.

## Results
 
- **Close to five working days saved in a typical reporting cycle** (my estimate, from memory). Before, outlets filled in the form in week 1, the area team had tidy Excel files with head office by Friday of week 2, and head office only started its analysis for the Board of Directors presentation on the Monday after. With RAISA, the data reaches head office as soon as an outlet submits, so that collecting-and-cleaning step disappears. Head office checks the summary, such as the percentages, instead of going through the whole dataset, and the area team can still see everything their outlets submitted.
- **Scale.** In 2021 the system served about 400 GraPARI outlets across four regional areas, with roughly 3,000 staff. These are approximate figures from that year.
- **Recognition.** It won the **Best Application of Sales Directorate** award in 2020, presented by the Vice President in office at the time.
- **Staying power.** As far as I know it is still in use today. After the award it kept growing, and extra menus were added so that other Telkomsel divisions could use it too.

## The problem
 
Before RAISA, the head office sent a Google Form link to the area teams, who passed it on to each outlet to fill in. Four things kept going wrong:
 
1. **Outlet names didn't match.** Typos and different spellings meant the area team had to check and correct the data before sending it to head office, and mistakes still slipped through.
2. **Numbers were written in different ways.** Scores and currency used "." or "," or no separator at all, so the area team had to clean those up before sending too.
3. **Totals were worked out by hand.** After an outlet submitted, revenue and target achievement had to be recalculated manually by the area team, which was harder still when the number formats didn't agree.
4. **Pulling out specific data was painful.** A spreadsheet couldn't give you just one period or a few outlets. The area team downloaded everything and filtered it afterwards, which took a lot of effort when dates and outlet names were written differently.

## The solution
 
RAISA is a web application that replaced the forms and spreadsheets with one central system. Outlets enter their reports in standard forms, the percentages are calculated by the app, and everything lands in one database. The question lists, number formats and the list of GraPARI locations are built into the forms, and the steps run in a fixed order, so there is only one right way to fill them in.
 
The system is internal. It is reachable only over VPN, and it is hosted and maintained on Telkomsel's own servers.
 
**What it handles**
 
- **Daily:** compiling the outlets' brief and debrief activity
- **Weekly:** backchecking, where an outlet's work, data, reports or procedures are re-checked, verified and validated. The percentage is calculated automatically.
- **Monthly:** approval of the revenue handover minutes and the sales target each outlet achieved.
- **Live percentages:** an estimate of the final percentage before the user submits, and the final value after submission.
- **Filtering and export:** filter by date, month or outlet, then download the result as Excel for further analysis in Excel, Tableau or Power BI.
- **Two ways to fill in:** type directly in the app, or upload an Excel template and let the values appear from it.
- **Guest and login modes:** the menus look much the same for everyone, but protected ones, such as the revenue handover minutes, ask for a login first.

## How it works
 
```mermaid
flowchart LR
    A["Outlet staff<br/>or team leader"] -->|"Daily: brief and debrief<br/>Weekly: backchecking"| APP["RAISA web app<br/>(internal, via VPN)"]
    A -->|"Or: upload an Excel template"| APP
    S["Supervisor"] -->|"Monthly: approves<br/>revenue handover"| APP
    APP -->|"Percentages calculated<br/>automatically"| DB[("Central database")]
    DB --> F["Filter by date,<br/>month or outlet"]
    F --> X["Excel download"]
    X --> BI["Analysis in Excel,<br/>Tableau or Power BI"]
```
 
Not everyone can do everything. Access depends on the role:
 
| Role | What they can do |
|---|---|
| GraPARI staff and team leaders | Fill in the daily brief and debrief and the weekly backchecking |
| Supervisors | Approve and view the monthly revenue handover for their own region |
| Selected management roles | See the revenue values |

## Who did what
 
| Who | What they did |
|---|---|
| Me, as developer | Wrote all of the code: the forms, the calculations, access by role, filtering and Excel export |
| Business process analysts | Worked out the reporting process the application had to follow |
| Testing team | Tested logging in, entering dummy data, filtering and downloading the results |

## Key decisions
 
| Decision | Why |
|---|---|
| **One central application instead of forms and spreadsheets** | Three of the four problems came from people typing the same things in their own way. One system with standard forms gives every outlet the same format. |
| **Data goes straight to head office** | Outlets submit once and head office receives it immediately. The area team no longer collects and re-sends files, but can still see what each outlet submitted, and head office checks the summary instead of the whole dataset. |
| **The app does the calculating** | Percentages for backchecking and targets are worked out automatically, with a preview before submission and a final value after. Nobody recalculates by hand, and there is less room for arithmetic mistakes. |
| **Excel upload with a locked-down template** | The people filling in the forms asked for a faster way than typing every answer. The template uses dropdown lists in every cell, so names and answers stay consistent, and the server still checks everything that arrives. |
| **Access by role and region** | Outlets fill in, supervisors approve and see only their own region, and only selected roles see revenue values. Sensitive numbers stay with the people who need them. |
| **Filters plus Excel export instead of building every report** | Analysts already work in Excel, Tableau or Power BI. I let them pull exactly the data they need and take it into the tools they know, rather than trying to replace those tools. |
| **Internal hosting behind VPN** | The data belongs to the company and stays inside its network. |

## Challenges and lessons
 
**Making the numbers agree, everywhere.** This was the hardest part. The forms have a lot of questions, and a single wrong formula is enough to lose people's trust. Users can press a button to preview their score before they submit, and that preview is calculated in the browser with jQuery. After submitting, the final score is calculated again. If the preview said 70% and the saved result said something else, that would be a serious mistake. Even when those two matched each other, a hand calculation could still disagree with both. So I tested every form against all three until they agreed, and outlets now see the same number before and after they submit.
 
**Filling in by Excel upload.** The forms have a lot of questions, and the people who fill them in asked for another way besides typing in the app: upload an Excel file and let the values appear from it. I took that on, even though it brought the old risk back, because a spreadsheet can be filled in wrongly just like the old forms were. So I built the Excel template with a dropdown list in every cell, which keeps outlet names, region names and the answers to every question consistent right to the end.
 
On the server, the uploaded values had to land in exactly the right columns and database fields. One wrong mapping would give wrong results, so I checked each column against the form it belonged to. I also had to assume someone might type something odd or harmful into a cell, such as a command that deletes a table or a whole database. To protect the system, the upload only accepts Excel files, and the values inside are filtered for characters that could be used to run commands. Everything that arrives is validated and treated as plain data, never as something to run.
 
**The download has to match the screen.** Data can be exported to Excel, and the values in the file must be exactly what the application shows. I checked the exported files against the screen for the same filters, so analysts can trust what they take into Excel, Tableau or Power BI.
 
**Guest and login modes.** Visitors who aren't logged in see much the same menus, but some of them need a login. Redirecting from the menu isn't enough, because someone could paste a link copied from a logged-in user. Every protected page checks the user's session itself before it shows anything, so a copied link doesn't open the door.
 
**Seeing only your own region.** Access is limited by region as well as by role. A supervisor can view and approve the revenue handover records of their own region only. If a supervisor tries to open another region's records, nothing is shown.

## Evidence
 
This is an internal Telkomsel system, so these are wireframes from the design phase with sample data, not screenshots of the live system.
 
| ![Login screen](img/raisa-1-login.png) | ![Menu for a supervisor](img/raisa-2-menu.png) |
|---|---|
| *Login screen* | *The menu for a supervisor: daily, weekly and monthly checklists, plus reporting* |
| ![A monthly checklist form](img/raisa-3-checklist.png) | ![A monthly checklist form](img/raisa-6-categories.png) |
| *A monthly checklist form. The outlet and date are chosen at the top, then each question gets one answer.* | *Questions are grouped into categories, picked from a dropdown* |
| ![Confirmation before saving](img/raisa-4-confirm.png) | ![Reporting results](img/raisa-5-reporting.png) |
| *A warning before saving: the data can't be changed afterwards* | *Reporting: filter by area, region, outlet and date, then view or download* |

## Need something similar?
 
I build web applications and automation workflows that fit how your team or business actually works. Available for remote freelance work (GMT+7).
 
📬 `brilly.arma@gmail.com`
 
🌐 [Portfolio website](https://brillyarma.github.io/) · [← Back to all projects](../README.md)
