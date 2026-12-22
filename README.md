<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="about/logo-dark.svg">
    <img src="about/logo.svg" height="84" alt="Diwan">
  </picture>
</p>
<!-- /logo -->

# Diwan

In Arabic a diwan (ديوان) was the office that kept the registers of the state. This one keeps the registers of a small security team: risks, assets, controls, incidents, vendors and actions, with drafts of eight policies and a report for leadership.

[![The dashboard with its sample company: the matrix of open risks and the maturity of six functions](about/shot-en.webp)](https://siteq8.github.io/Diwan/)

The whole tool is one page, `index.html`. It has no server, no account and no tracking, and what you write stays in your browser.

## Open it

Go to [siteq8.github.io/Diwan](https://siteq8.github.io/Diwan/), or open `index.html` from a clone. It starts with an invented company, so that you can look around. Press **Start your own register** when you are ready, and then:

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
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

Diwan is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). The book’s examples of risks and policies belong to one invented company kept in Diwan, so they stay consistent from one edition to the next and change together when a framework or a rule changes. It adds:

- The 22 categories of NIST CSF 2.0, scored one by one to see where a programme stands (chapter 4, Laws, Regulations, and Standards)
- A risk register with a five by five matrix, for readers to fill with a case of their own (chapter 5, Principles of Security Engineering and Risk)
- An incident log and an action plan, where each action names the incident behind it (chapter 19, Security Operations, Threat Intelligence and Incident Response)
- A short report to leadership, written from the registers as they stand today (chapter 21, People, Culture and Workforce)

The [About page](https://siteq8.github.io/Diwan/about/) shows where each of these lands in the book.

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

يجمع ديوان سجلات الفريق الأمني الصغير في صفحة واحدة، من المخاطر والأصول إلى الحوادث والموردين وخطة العمل، وفيه مسودات ثماني سياسات وتقرير يرفع إلى الإدارة.

أعدها [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

أمثلة الكتاب عن المخاطر والسياسات تخص شركة واحدة متخيلة محفوظة في ديوان، فتبقى متسقة من طبعة إلى طبعة وتعدل معا إذا تغير إطار أو حكم.

- سجل مخاطر بمصفوفة خمسة في خمسة، يحل فيه القارئ تمارين الفصل بأرقامه (الفصل 3، إدارة المخاطر)
- فئات إطار NIST CSF 2.0 وعددها 22، يعطي القارئ كلا منها درجة فيعرف مستوى برنامجه (الفصل 4، الحوكمة والسياسات والأطر والامتثال)
- تقرير قصير يرفع إلى الإدارة، يكتب من السجلات كما هي اليوم (الفصل 4، الحوكمة والسياسات والأطر والامتثال)
- سجل حوادث وخطة عمل، يربط القارئ فيهما كل إجراء بالحادثة التي أوجبته (الفصل 15، الاستجابة للحوادث والتحقيق الرقمي)

في [صفحة عن الأداة](https://siteq8.github.io/Diwan/about/ar/) موضع كل إضافة من فصول الكتاب.

<br clear="both">

</div>
<!-- /about -->

## License

MIT. See [LICENSE](LICENSE).
