# <img src="about/mark.svg" width="36" height="36" alt="" align="center"> Diwan

<!-- film -->
![Ten seconds of Diwan: a red number in the matrix is opened, the likelihood of its risk goes from 4 to 2, and the report says one critical risk instead of two](about/flow.gif)

A small security team’s registers on one page, from risks to policies.

**[Open it](https://siteq8.github.io/Diwan/)** | [How it works](https://siteq8.github.io/Diwan/about/) | [بالعربية](#بالعربية)
<!-- /film -->

In Arabic a diwan (ديوان) was the office that kept the registers of the state. This one keeps the registers of a small security team: risks, assets, controls, incidents, vendors and actions, with drafts of eight policies and a report for leadership.

The whole tool is one page, `index.html`. It has no server, no account and no tracking, and what you write stays in your browser. A clone opened from your own disk works too.

## Begin

It starts with an invented company, so that you can look around. Press **Start your own register** when you are ready, and then:

1. Name the organisation and the person who leads its security.
2. List ten assets the business cannot do without.
3. Write down ten risks, the ones that worry you most.
4. Score the 22 categories of NIST CSF 2.0, honestly.
5. Read the report. It is your first picture of where you stand.

## What is in it

| View | What it holds |
|---|---|
| Dashboard | The matrix of open risks, the maturity of the six functions, the five highest risks and the next five dates |
| Executive report | A short report written from the registers, to print or save as PDF |
| Risks | Likelihood, impact, treatment, owner, status and target date. A number in the matrix shows its risks alone |
| Assets | Systems, data, services and sites, with an owner and how critical each one is |
| Controls | The 22 categories of NIST CSF 2.0, each with a score from 0 to 5 |
| Incidents | Severity, status, who leads, and what was done |
| Vendors | What each one can reach, its risk tier and its next review |
| Action plan | What has to be done, by whom and by when, with the late ones marked |
| Policies | Acceptable use, passwords, incident response, backup, access control, remote work, vendors and data classification, to download as Markdown or print |
| Data and settings | The name of the organisation, the backup, the sample company and the way to erase everything |

![The controls view: the categories of the Govern function with their scores](docs/screenshots/controls.webp)

## How it counts

- **A risk** scores likelihood times impact, each from 1 to 5, before the treatment. A score up to 4 is low, from 5 medium, from 10 high and from 16 critical.
- **A control** scores from 0 to 5: not performed, ad hoc, repeatable, defined, managed and measured, optimised. The scale is a common one for maturity. NIST CSF does not define it.
- **The percentage** on the dashboard is the sum of the 22 scores out of the highest possible sum.

![The report: where the company stands, its risks and its incidents](docs/screenshots/report.webp)

## Your data

- The register is kept in the storage of your browser, which the browser or its user can clear. Export a backup after every session that matters.
- The backup is one JSON file. It moves the register to another browser, or hands it to a colleague or an auditor.
- An imported file is read field by field as plain text, so a file from somebody else cannot run anything in the page.
- The sample company is never stored and never mixes with your register.

## Limits

- It is made for one person in one browser. It has no accounts, no sharing and no history of changes.
- There is one score for each risk, and no second one after the treatment.
- The descriptions of the NIST categories are short, in our own words. The [framework](https://www.nist.gov/cyberframework) has the full text.
- The policies are first drafts. Fit them to your laws, your regulator and your business before you adopt them.
- The page is in English only.

<!-- about -->
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

The risk register in Chapter 5 of my textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/), has the columns of this one, so readers can fill one here with a case of their own. The NIST categories go with Chapter 4, and the incidents and the action plan with Chapter 19.

Diwan is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## بالعربية

<!-- film-ar -->
سجلات فريق أمني صغير في صفحة واحدة، من المخاطر إلى السياسات.

**[افتحها](https://siteq8.github.io/Diwan/)** | [شرحها](https://siteq8.github.io/Diwan/about/ar/)
<!-- /film-ar -->

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

في تمارين فصل إدارة المخاطر من كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/) سجل مخاطر يعده القارئ ومصفوفة من خمسة في خمسة، وكلاهما هنا ينتظر أن يملأه، أما فئات NIST CSF فمع الفصل الرابع، وسجل الحوادث وخطة العمل مع الفصل الخامس عشر.

ديوان من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## Licence

MIT. See [LICENSE](LICENSE).
