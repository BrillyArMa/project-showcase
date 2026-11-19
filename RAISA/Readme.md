# RAISA: Reporting & Analysis Integrated System for Area

![RAISA Picture](https://github.com/BrillyArMa/BrillyArMa.github.io/blob/b8ba8169f1a75975eca14a849e38dbaa73739185/assets/img/raisa.png)

> A web app that replaced Google Forms and spreadsheets for GraPARI, Telkomsel's customer service outlets. Outlets report once, in one place, and the numbers are calculated for them.

| **Role** | Developer |
|---|---|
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
