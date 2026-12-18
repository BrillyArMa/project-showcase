# Widuri Ekskul: Extracurricular Registration & Information System

![Ekskul Widuri Picture](https://brillyarma.github.io/assets/img/ekskul.png)

> A website for a high school's extracurricular activities. Students find the activities, sign up online and see their grades, and teachers run their own pages.

| At a glance  | Details                                               |
| ------------ | ----------------------------------------------------- |
| **Role:**    | Developer                                             |
| **Period:**  | 2017-2019                                             |
| **Type:**    | Web application                                       |
| **Context:** | University project, used by SMA Widuri                |
| **Team:**    | Me, with help from the school's staff to introduce it |

![CodeIgniter](https://img.shields.io/badge/CodeIgniter-EF4223?style=flat&logo=codeigniter&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) ![Public web application](https://img.shields.io/badge/Public_web_application-555555?style=flat)

> ℹ️ **Status:** No longer online. The site ran until about 2019-2020, when the server and domain were no longer renewed.

## Results

- **Scale.** About 270 students, around nine extracurricular activities (each with its own teacher), and two teachers from student affairs, the head and the deputy. These are approximate figures from memory.
- **Real use.** The school liked it and kept using it from 2018 to 2019. It started in 2017 as a university assignment.
- **Information in one place.** How to join an activity and when it meets, which students used to struggle to find out, were now on one site that anyone could open.

## The problem

Extracurricular activities are compulsory for every student at SMA Widuri, but students had a hard time finding out how to join one and when it met. One new student almost never attended any activity for a whole semester because the information never reached them.

## The solution

Widuri Ekskul is a public website. Anyone can browse the activities, their teachers, schedules, photos and news, without logging in. Students log in to sign up for an activity and see their grades. Teachers log in to give grades and post news. Student affairs staff create the accounts, keep the activity pages up to date and help when someone forgets a password.

**What it handles**

- **Activity profiles:** description, photos, schedule, how long it runs, how many students have signed up, and the teacher's name
- **Teacher profiles:** a short biography of each activity's teacher
- **News:** a notice board like the school's wall magazine, but only for extracurricular activities
- **Online sign-up** for an activity
- **Grades:** a score plus written feedback on what the student can improve, visible to the student
- **Teacher tools:** give grades, and post news with photos and videos
- **Admin tools:** manage activity descriptions and schedules, users and access rights
- **Mobile friendly:** works on a smartphone as well as a computer

## How it works

```mermaid
flowchart LR
    V["Visitors<br/>(no login)"] -->|"browse"| P["Public pages<br/>activities, teachers, schedules, news"]
    ST["Students"] -->|"sign up, see grades"| M["Logged-in area"]
    T["Activity teachers"] -->|"grade, post news"| M
    A["Student affairs<br/>(superuser)"] -->|"manage pages and access,<br/>create accounts,<br/>reset passwords"| M
    M --> DB[("Database")]
    P --> DB
```

Everyone has a different level of access:

| Who                                | What they can do                                                                                                                                                                                |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Visitors (no login)                | Browse the activities, teachers, schedules, photos and news.                                                                                                                                     |
| Students                           | Everything a visitor can, plus sign up for an activity and see their own grades.                                                                                                                 |
| Activity teachers                  | Give grades and post news. In the admin panel they only see the News and Grades menus.                                                                                                           |
| Head and deputy of student affairs | Hold the superuser account: they see every menu, manage activity descriptions and schedules, manage the list of users and access rights, create accounts, and help when a password is forgotten. |

## Who did what

| Who                                                   | What they did                                                                                            |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Me, as developer                                      | Built the whole application, then handed the superuser account to the head and deputy of student affairs.|
| The school's vice principal and student affairs staff | Helped introduce the application to students and teachers. |        

## Key decisions

| Decision                                             | Why                                                                                                                                                                        |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Information is public, login is only for actions** | The problem was that students couldn't find information. Anyone can read about the activities, and a login is only needed to sign up, give grades or post news.            |
| **Student affairs staff create the accounts**        | Extracurriculars are compulsory for every student, so staff create the accounts for all new students and each teacher. Every account belongs to a real student or teacher. |
| **Teachers post their own news**                     | Each teacher publishes news about their own activity, so announcements stay current without waiting for someone else.                                                      |
| **Teachers only see what they need**                 | Activity teachers can only open the news and grades menus. The list of users and the access settings belong to the superuser account.                                      |
| **A score plus written feedback**                    | Teachers can give a number and also explain what to improve, so students learn more than just the result.                                                                  |

## Challenges and lessons

**A public application has to be careful.** Anyone on the internet can try to use it. Logins work with sessions, text input is filtered for special characters that could be used to run commands, and uploads have a size limit, because teachers add photos and videos together with their descriptions and news.

**Planning for after I left.** The site stopped when I started working and no one at the school could look after it, including renewing the server and the school's domain. It taught me to talk about hosting costs and handover with the client from the start: who pays for the server and the domain, and who looks after the application once I'm gone.

## Evidence

Screenshots of the application when it was live. The student view uses a test account, photos are blurred, and personal details are hidden. The admin panel is shown with the superuser account, so every menu is visible; activity teachers only see News and Grades.

| ![Public home page](img/ekskul-1-home.png)                                     |   <img src="img/ekskul-2-mobile.png" alt="The site on a smartphone" width="260">   |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| _The public home page (photos blurred)_                                          | _The same site on a smartphone (photos blurred)_                      |
| ![Student score summary](img/ekskul-3-student-score.png)                                | ![Entering score](img/ekskul-4-fill-score.png)            |
| _A student's score summary_                                     | _The scoring page in the admin panel (personal details hidden)_ |
| ![Public_news_page](img/ekskul-5-news.png)    | ![Managing news](img/ekskul-6-managing-news.png)                                                                  |
|  _The public news page_                                |   _Managing activity news in the admin panel_                                                                 |

The public menu still shows a "register" link left over from an early version. In practice, accounts were always created by student affairs staff.

## Where this fits

The same approach suits any place that publishes activities, takes sign-ups and tracks participants: schools, universities and student organizations, sports clubs, training centers, and community groups.

## Need something similar?

I build web applications and automation workflows that fit how your team or business actually works. Available for remote freelance work (GMT+7).

📬 `brilly.arma@gmail.com`

🌐 [Portfolio website](https://brillyarma.github.io/) · [← Back to all projects](../README.md)
