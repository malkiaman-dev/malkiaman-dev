<p><img src="./assets/banner.svg" width="100%" alt="Malki Aman. Data Analyst, AI Automation Engineer and Web Solutions Engineer."></p>

I find the errors in data, automate the work around it, and build the software people use to act on it. I do this for a World Bank-funded survey programme and for businesses in Pakistan, and I teach artificial intelligence, Power BI and data analytics.

Gold Medalist, BS Computer Science, University of Swabi (2025). Based in Islamabad.

**[mail.malkiaman@gmail.com](mailto:mail.malkiaman@gmail.com)** &nbsp; **[LinkedIn](https://www.linkedin.com/in/malkiaman-dev/)** &nbsp; **[zamatechnology.com](https://zamatechnology.com)**

| Role | What I do |
| :-- | :-- |
| **[Data Analyst](#data-analytics-and-data-quality)** | Data quality checks, analysis, and Monitoring & Evaluation and web dashboards |
| **[AI Automation Engineer](#ai-engineering-and-automation)** | LLM workflows, machine learning apps and data collection |
| **[Web Solutions Engineer](#web-and-app-engineering)** | Online stores, web platforms, mobile and desktop apps |

## Data analytics and data quality

### Catching bad survey data while the team is still in the field

<p><img src="./assets/survey-qa.webp" width="100%" alt="Six survey exports (listing, tracking, household, student, school and driver) go through Python checks within each survey and between surveys, producing a daily error log, enumerator performance and a weekly summary with dashboards."></p>

At Alliance of Excellence I built the Python pipeline that validates six linked surveys. It cut manual QA effort by about 65%. Supervisors now fix problems within 24 hours instead of 3 to 5 days, and rule changes that took days take minutes.

<p><img src="./assets/dashboard.webp" width="100%" alt="The survey quality dashboard filled with sample data: error totals, filters, an error trend over time, and errors by severity and district."></p>

I also built the monitoring dashboard the team works from. It tracks field progress and errors by district and enumerator, gives each role its own access, and exports Word, PDF and Excel reports. The screenshots show sample data.

`Python` `pandas` `YAML` `SurveyCTO` `Power BI` `Next.js`

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/malkiaman-dev/crop-yield-prediction"><img src="./assets/crop.webp" width="100%" alt="Crop yield form with a predicted wheat yield for Punjab."></a>
<h3>Crop yield prediction</h3>
Estimates yield for 13 crops across 111 districts of Pakistan from rainfall, temperature and pesticide use, with a PDF report.
<br><br><sub>Python, Flask, scikit-learn. <a href="https://github.com/malkiaman-dev/crop-yield-prediction">Source</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/malkiaman-dev/PIDC_Workplan_Maker"><img src="./assets/workplan.webp" width="100%" alt="Workplan Maker form with fields for district, staffing and dates."></a>
<h3>Fieldwork workplan maker</h3>
Turns staffing and targets into a survey schedule that skips weekly offs and Pakistan's public holidays, with CSV and Word export.
<br><br><sub>JavaScript, HTML, CSS. <a href="https://github.com/malkiaman-dev/PIDC_Workplan_Maker">Source</a></sub>
</td>
</tr>
</table>

**Quarry data system:** a form and Excel import for crusher and quarry records, with a Power BI dashboard. Flask, MySQL.

## AI engineering and automation

**AI lead generation** crawls company websites, scores each lead and drafts the outreach. It cut prospecting time by about 80%.

`n8n` `LLM APIs` `Selenium` `Python`

<table>
<tr>
<td width="50%" valign="top">
<a href="https://urine-hydration-stone-risk-detectio.vercel.app"><img src="./assets/hydration.webp" width="100%" alt="Hydration screening app home page with a sample risk summary."></a>
<h3>Hydration and stone risk screening</h3>
Estimates hydration and kidney stone risk from a photo of a urine sample. Built for a medical student's project, for education and not diagnosis.
<br><br><sub>FastAPI, OpenCV, scikit-learn, React. <a href="https://urine-hydration-stone-risk-detectio.vercel.app">Live demo</a>, <a href="https://github.com/malkiaman-dev/Urine-Hydration-Stone-Risk-Detection-System">source</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/malkiaman-dev/customer-feedback-chatbot"><img src="./assets/chatbot.webp" width="100%" alt="FAQ chatbot home screen with suggested questions."></a>
<h3>FAQ chatbot</h3>
Answers questions from a set of FAQs and shows the source of each answer. It also works without an AI key.
<br><br><sub>Python, Streamlit, Gemini. <a href="https://github.com/malkiaman-dev/customer-feedback-chatbot">Source</a></sub>
</td>
</tr>
</table>

| Project | What it does |
| :-- | :-- |
| **AI shopping assistant** | Recommends phones from [Mobile Island](https://mobileisland.com.pk)'s own stock and answers store questions. PHP, Groq. |
| **[Google Maps lead platform](https://github.com/malkiaman-dev/GoogleMapDataExtractor)** | Runs searches as background jobs, shows live progress, and exports leads to CSV and Excel. The public source is the original script. FastAPI, Next.js, PostgreSQL, Docker. |
| **[Y Combinator lead collector](https://github.com/malkiaman-dev/Y-Combinator-Lead-Scraper)** | Gathers company and founder details from YC pages, saves as it goes and skips duplicates. Python, Selenium. |
| **[ACBAR tender collector](https://github.com/malkiaman-dev/ACBAR-Jobs-Scraper-App)** | Collects vehicle tenders from the ACBAR portal through a small web app. FastAPI, Selenium. |
| **[AFR page extractor](https://github.com/malkiaman-dev/AFR.com_Property-Scraper)** | Signs in with your own account and saves page details to CSV and JSON. Python, Selenium. |
| **[Email automation tools](https://github.com/malkiaman-dev/Email-Automation-System)** | Five apps that send campaigns, find blocked batches, and clean bounces, lists and inboxes. Python, PyQt6. |
| **eBay product research** | Finds listings that sell every week in the US, UK and Australia. Python and a Chrome extension. |
| **TikTok upload dashboard** | My dashboard and bulk upload feature, added to the open-source [TiktokAutoUploader](https://github.com/makiisthenes/TiktokAutoUploader). |

## Web and app engineering

### Mobile Island, a phone store that sells online

<p><a href="https://mobileisland.com.pk"><img src="./assets/mobile-island.webp" width="100%" alt="Mobile Island home page with smartphones, earbuds, a smart watch and a power bank."></a></p>

The online store of a mobile phone shop in Islamabad, formerly Phones Dukan. It has product variations, wholesale orders, order tracking, live price guides by budget and a full admin panel. **[Visit the store](https://mobileisland.com.pk)**

`PHP` `MySQL` `JavaScript` `SEO`

### Mobile Island POS, the shop's billing system

<p><img src="./assets/pos.webp" width="100%" alt="Mobile Island POS with sample data: a home screen with sales, cash and stock totals, and a list of sale invoices."></p>

A Windows app for billing, stock and accounts. It covers sales tax invoices, purchases, payments by cash, JazzCash and Easypaisa, low stock alerts, and profit and tax reports. It works offline and backs itself up every day. Shown with sample data.

`Electron` `React` `SQLite`

### Globvia, an app for students looking abroad

<p><img src="./assets/globvia.webp" width="100%" alt="Four Globvia screens: the discover feed, eligibility filters, a summer school listing, and saved deadlines."></p>

An Android app that helps university students in Pakistan find scholarships, internships and funded programmes, and see which ones they qualify for. I designed it in Figma and built the app, the API and the admin panel. In development.

`React Native` `Expo` `TypeScript` `Node.js` `PostgreSQL` `Figma`

### More web and desktop work

<table>
<tr>
<td width="50%" valign="top">
<img src="./assets/onrent.webp" width="100%" alt="OnRent home page with the headline Rent a home you'll love coming back to, and a property search bar.">
<h3>OnRent</h3>
A rental marketplace for homes, short stays and business spaces in six cities, in English and Urdu.
<br><br><sub>React, Node.js, Express, MySQL. Private repository.</sub>
</td>
<td width="50%" valign="top">
<a href="https://pidc-roan.vercel.app"><img src="./assets/pidc.webp" width="100%" alt="PIDC website home page with the headline Behind every number is a family, beside a map of Pakistan."></a>
<h3>PIDC website</h3>
A site for a research and evaluation consultancy. An interactive map of Pakistan links each district to its projects, with 20 case studies.
<br><br><sub>Next.js, TypeScript. <a href="https://pidc-roan.vercel.app">Preview</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://techtidestudio.com"><img src="./assets/techtide.webp" width="100%" alt="TechTide Studio home page with the headline Digital solutions built for modern businesses, and four service cards."></a>
<h3>TechTide Studio</h3>
An animated website for a digital agency, with its services, portfolio and contact forms.
<br><br><sub>React, Vite, Three.js, Framer Motion, GSAP. <a href="https://techtidestudio.com">Visit the site</a>, <a href="https://github.com/malkiaman-dev/TechTideStudio">source</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://zamatechnology.com"><img src="./assets/zama.webp" width="100%" alt="Zama Technology home page with a 3D robot beside the headline Websites, software and AI systems that deliver results."></a>
<h3>Zama Technology</h3>
A software company site with 3D graphics, service pages and lead capture.
<br><br><sub>React, Vite, Three.js, GSAP. <a href="https://zamatechnology.com">Visit the site</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="./assets/haseen-billing.webp" width="100%" alt="Haseen Billing dashboard with sample data: money owed, overdue amounts by age, and top balances.">
<h3>Haseen Billing</h3>
Invoicing for a printing company. It shows who owes what and how late they are, makes PDF invoices and receipts, and prepares WhatsApp reminders.
<br><br><sub>Python, SQLite, JavaScript. Portable Windows app.</sub>
</td>
<td width="50%" valign="top">
<img src="./assets/balance-ledger.webp" width="100%" alt="Balance Ledger dashboard with sample data: receivables, payables, currency profit and recent activity.">
<h3>Balance Ledger</h3>
Replaced a 69-account Excel workbook. It works out every balance from the entries, tracks currency deals and their profit, and lists where the old formulas were wrong.
<br><br><sub>Node.js, SQLite, Electron. Windows app.</sub>
</td>
</tr>
</table>

**Merlin Marks store:** a jewellery and gifts shop built on Bagisto, with a custom design, Pakistani payment methods and shipping. Laravel, PHP.

Billing and ledger screenshots show sample data.

## Skills

| Area | Tools |
| :-- | :-- |
| **Data analytics** | Python, pandas, SQL, Power BI, DAX, Power Query, Excel |
| **Data quality** | Validation rules, cross-survey checks, SurveyCTO, error reporting |
| **AI engineering** | LLM APIs, AI agents, prompt engineering, n8n, scikit-learn, OpenCV |
| **Automation** | Selenium, FastAPI, background jobs, Chrome extensions |
| **Web engineering** | React, Next.js, TypeScript, Tailwind CSS, Node.js, Express, PHP, Laravel, WordPress |
| **Apps and databases** | React Native, Electron, PostgreSQL, MySQL, SQLite |

## Experience

| Role | Dates |
| :-- | :-- |
| **Data Quality Analyst**, Alliance of Excellence | Dec 2025 to present |
| **Automation and Web Solutions Engineer**, Zama Technology | Jan 2026 to present |
| **Artificial Intelligence Trainer**, Bano Qabil Pakistan | Oct 2026 to present |
| **Data Analyst**, GSpec Technologies | Nov 2025 to Jul 2026 |
| **Business Intelligence Instructor**, Global Ecom Hub | Jun 2026 to Sep 2026 |
| **Data Analytics Trainer**, Human Care Foundation | Aug 2026 to Sep 2026 |
| **Web Development Trainer**, Digital Empowerment Network | Mar 2024 to Apr 2024 |

<details>
<summary><b>Awards and certificates</b></summary>
<br>

- First Runner-Up, Climate Theme, IEEEP Fair 2024, Karachi Expo Centre
- The Catalyst GIKI Incubator (2024) and Net Zero Challenge, National Incubation Centre Peshawar (2023 to 2024)
- HTML, CSS and JavaScript for Web Developers, Johns Hopkins University (Coursera)
- Certificate in IT, Web Software and Mobile Web Development (NAVTTC)
- Information Representation and Data Organization (Huawei Talent Online)

</details>

## Work with me

If you have data you can't trust, a task your team repeats every day, or a product to build, email me at **[mail.malkiaman@gmail.com](mailto:mail.malkiaman@gmail.com)**.
