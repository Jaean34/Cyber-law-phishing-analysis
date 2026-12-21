# Project 01 - Legal Analysis of Phising Crimes in Personal Data Theft in Indonesian Digital Banking

Dibuat: 19 Desember 2026 23.21

## Legal Analysis of Phising Crimes in Personal Data Theft in Indonesian Digital Banking

### Project Overview

A public-source case study examining the creation and sale of phishing links impersonating Bank BNI (disclosed by Polda Metro Jaya in September 2023) through evidence verification, Indonesian law, and security control alignment. It maps potential offenses—primarily **Law 1/2024 (ITE Law) Articles 34 & 35** and **Law 27/2022 (PDP Law) Article 65**—while assessing mitigation gaps against **ISO/IEC 27002:2022** and **NIST CSF 2.0** without claiming direct forensic access.

- **Scope & Method:** Evidence classification (facts, allegations, interpretations, and evidence gaps), triangulation across police releases and national media, actor/IP asset mapping, and a 1–5 risk register
- **Key Findings:** Core case details are publicly confirmed with no evidence of an internal bank breach, though sales-versus-profit figures show inconsistencies and victim counts, charges, and verdicts remain absent from open sources
- **Core Recommendations:** Phishing-resistant authentication (passkeys or device-bound tokens), SLA-backed domain and bot takedowns, forensic SOPs, and a 3×24-hour breach notification playbook

### Project Type

Academic cybersecurity law & governance case study (Group Project — Team of 2 students + advisor, Pembangunan Jaya University).

### Research Focus

The study centers on a phishing-as-a-service scheme: a suspect (initials AV) built phishing scripts imitating BNI's login page, connected them to a Telegram bot to harvest customer data, and sold the packages for Rp100,000–Rp500,000 per link. Three guiding questions frame the work:

- How far can the case facts be verified through public sources?
- Which regulations could apply to the conduct?
- Which security controls need strengthening?

### Research Methodology

A qualitative case-study design combining a normative legal approach with document-based governance assessment. Data came from secondary sources: police releases, national news outlets (Republika, Liputan6, Metro TV, [Niaga.Asia](http://niaga.asia/), Tempo), legislation, and standards.

The analysis ran through seven stages: building an evidence register, triangulating sources, testing numerical consistency, classifying findings as fact / allegation / interpretation / evidence gap, pairing prohibition articles with sanction articles, scoring controls using a criteria–condition–evidence–finding–gap framework, and building a risk register scored as impact × likelihood on a 1–5 scale. The researchers had no access to bank logs, forensic devices, or case files, so no forensic or audit claims were made.

### Legal & Security Frameworks

- UU ITE (Law 11/2008 as amended by Law 19/2016): Articles 30, 32, 35, 36, 28(1), and 34, paired with their sanctions.
- Criminal Code (KUHP): Article 263 (document forgery) and Article 378 (fraud).
- UU PDP (Law 27/2022): unlawful data collection and processing, controller security duties, and the 3×24-hour breach notification rule.
- PP 71/2019 and POJK 11/POJK.03/2022: electronic system security and bank IT risk management.
- POJK 6/POJK.07/2022: consumer protection in financial services.
- Copyright Law (28/2014) and Trademark Law (20/2016): brand and interface infringement.
- International benchmarks: ISO/IEC 27001:2022 and 27002:2022 (controls 5.7, 5.24–5.28, 6.3, 8.5), NIST CSF 2.0, the Budapest Convention, and GDPR.

### Key Findings

- Core facts are confirmed by official police statements, but there is no evidence the bank's systems were breached.
- Police charged the suspect under several UU ITE articles and Article 263 of the Criminal Code; the group's analysis agrees and adds Article 34 (selling hacking tools) for the tool seller.
- The number of links sold (~60 at up to Rp500,000 each, max ~Rp30 million) does not match the reported ~Rp70 million profit, an inconsistency the paper flags.
- No verdict, victim count, or case file was found, which the authors record as evidence gaps.
- Criminal application of the PDP Law to 2023 conduct is questionable because its adjustment period ran until October 2024.
- The risk matrix rates fake-brand phishing sites and internal data leakage as high risks (scores 20 and 15).

### My Contributions

**Karine**

- Assisted in paraphrasing and refining selected sections of the research paper.
- Helped improve sentence structure and readability.
- Contributed to the preparation of the written report.

**Keren**

- Contributed to the research and development of the manuscript.
- Led the preparation of the main research content.

### Learning Outcomes

Practiced editing technical and legal drafts for clarity and consistency, and learned how to scope portfolio entries accurately when collaborating across parallel coursework. on Personal Data Protection.

- Government Regulation No. 71 of 2019.
- Relevant Financial Services Authority (OJK) regulations.

### Publication

Prepared for JITUS: Journal Information Technology for Urban Society (ISSN 2774-5198), published by Pembangunan Jaya University, available at [ojs.upj.ac.id/index.php/JITUS](http://ojs.upj.ac.id/index.php/JITUS). Volume, number, and publication date are still placeholders in the manuscript, so the article appears to be submitted or in press rather than formally published.

### References

The article cites 29 sources. The main ones:

- Tribrata News Polri (2023), police release on the BNI phishing arrest.
- Republika, Liputan6, Metro TV, Niaga.Asia, and Tempo (2023), national news coverage of the case.
- Law 11/2008 and Law 19/2016 (UU ITE); Law 27/2022 (PDP); Law 1/2023 (new KUHP); Law 1/2024 (second UU ITE amendment); Law 1/1946 (old KUHP).
- PP 71/2019; POJK 11/POJK.03/2022; POJK 6/POJK.07/2022; POJK 22/2023.
- ISO/IEC 27001:2022 and 27002:2022; NIST CSF 2.0; Budapest Convention; GDPR.
- Prior studies by Agusthin et al. (2024), Amru et al. (2025), Hasanudin (2026), Fratama (2025), and Fitrianto et al. (2025).

**Disclaimer -** This project is an academic legal analysis based on publicly available sources. It does not constitute an official audit, forensic investigation, or legal determination of individual liability.