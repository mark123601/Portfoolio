# Mark Grintšin | IT Portfolio

A personal, bilingual portfolio presenting my IT studies, practical projects and technical skills.

**Live portfolio:** https://mark123601.github.io/Portfoolio/

**GitHub:** https://github.com/mark123601

Last updated: 8 December 2026

## About

I am an IT Systems Junior Specialist student at **Rakvere Ametikool** (study group IT25). I am interested in computer hardware, networking, Linux and Windows administration, virtualisation and server services.

The portfolio focuses on practical work completed through school assignments and personal projects. It is intended to give a clear picture of what I have configured, tested and learned.

## Website features

- Estonian and English language switch. The selected language is saved in the browser.
- Dark and light themes.
- Responsive layout and mobile navigation.
- Project filters for servers, networking, hardware, automation and game servers.
- Project detail windows with descriptions, work completed, technologies and status.
- Interactive network diagram with selectable TrueNAS, Zabbix, Samba AD DC and client nodes.
- Estonian and English CV downloads in PDF and Word formats, with an in-page PDF preview for both CVs and the motivation letter.
- Contact form that prepares an email in the visitor's default email application.
- Keyboard focus styles and a skip-to-content link.

The contact form does not submit data to a server. It opens an email draft using the visitor's configured email application.

## Projects

| Project | Summary | Status |
| --- | --- | --- |
| **TrueNAS** | Set up a TrueNAS SCALE virtual machine in Hyper-V, storage and an SMB share, including user and group permissions. | Completed |
| **Zabbix** | Installed Zabbix 7.0 on Ubuntu with MySQL and Apache2, then connected a Windows 11 client through SNMP. | Completed |
| **Samba AD DC** | Configured a Samba Active Directory domain controller, DHCP, DNS and file sharing. Connected virtual machines in one private network and integrated the environment with Zabbix monitoring. | Completed; online documentation available |
| **PC hardware diagnostics** | Troubleshot a desktop PC and identified a faulty RAM module. Also have experience assembling, disassembling and maintaining computers. | Practical experience |
| **PowerShell** | Practised scripting basics and Windows administration tasks, including files, permissions, processes, backups and services. | School coursework |
| **Minecraft server** | Helped configure a modded Minecraft server remotely with a friend. | Basic setup completed |
| **Counter-Strike 1.6 server** | Working on an Ubuntu Server-based game server with AMX Mod X and Warcraft plugins. | In progress |

The Counter-Strike 1.6 project is intentionally shown without an image while work and documentation are unfinished.

## Technical focus

- **Operating systems:** Windows 10/11, Fedora and Ubuntu.
- **Virtualisation and servers:** Hyper-V, virtual machines and TrueNAS.
- **Networking:** IP addressing, DHCP, DNS, LAN and Cisco Packet Tracer.
- **Directory and monitoring services:** Samba AD DC, SMB, Zabbix and SNMP.
- **Scripting:** PowerShell and Bash (intermediate self-assessed level).
- **Hardware:** PC assembly, maintenance, troubleshooting and diagnostics.
- **Programming:** C and Python (beginner level).
- **Web technologies:** HTML, CSS and JavaScript (beginner level; limited practical experience); PHP (very limited practical experience).
- **Version control:** Git and GitHub (basic knowledge; familiar with pushing commits to GitHub).

Skill levels shown in the portfolio are based on my current self-assessment and practical experience.

## Additional learning

I am registered for the course **“Tehnoloogia tarbijast loojaks”** (course code **LTAT.TK.011**), taking place from **25 January to 11 April 2027**.

## Documents

The portfolio's Documents section includes current Estonian and English CV versions in PDF and Word formats, plus PDF previews for both CVs and the motivation letter:

- [CV – Estonian (PDF)](documents/CV_Mark_Grintsin_Trinidad_Wiseman.pdf)
- [CV – Estonian (Word)](documents/CV_Mark_Grintsin_Trinidad_Wiseman.docx)
- [CV – English (PDF)](documents/CV_Mark_Grintsin_Trinidad_Wiseman_EN.pdf)
- [CV – English (Word)](documents/CV_Mark_Grintsin_Trinidad_Wiseman_EN.docx)
- [Motivation letter for Trinidad Wiseman (PDF)](documents/Motivatsioonikiri_Trinidad_Wiseman.pdf)

The application documents are prepared for an enterprise internship opportunity at Trinidad Wiseman, with a preference for the Rakvere office.

Online project documentation pages are available for TrueNAS, Zabbix and Samba AD DC. They are concise web versions based on the original school documents and selected screenshots, not exact copies of the original Word files.

## Repository structure

```text
Portfoolio/
├── index.html
├── portfolio.css
├── portfolio.js
├── education.html
├── koodilehekulg.html
├── documents.html
├── documents/
│   ├── truenas.html
│   ├── zabbix.html
│   ├── samba-ad-dc.html
│   ├── CV_Mark_Grintsin_Trinidad_Wiseman.pdf
│   ├── CV_Mark_Grintsin_Trinidad_Wiseman.docx
│   ├── CV_Mark_Grintsin_Trinidad_Wiseman_EN.pdf
│   ├── CV_Mark_Grintsin_Trinidad_Wiseman_EN.docx
│   └── Motivatsioonikiri_Trinidad_Wiseman.pdf
└── assets/
    └── projects/
        ├── truenas.webp
        ├── zabbix.webp
        ├── samba-ad-dc.jpg
        └── project-details/
            ├── truenas-detail.webp
            ├── zabbix-detail.webp
            └── samba-detail.webp
```

- `index.html` contains the portfolio sections and page structure.
- `portfolio.css` contains the shared layout, responsive rules and colour themes.
- `portfolio.js` contains language text, project details and interactive behaviour.
- `documents/` stores the current Estonian and English CV files (PDF and Word), the motivation letter PDF, and project documentation pages.
- `assets/projects/` contains lightweight homepage thumbnails. `assets/projects/project-details/` stores full-resolution screenshots for project detail views.
- `documents.html` redirects visitors to the Documents section on the main page.

The site uses plain HTML, CSS and JavaScript. No build step or external JavaScript framework is required.

## Run locally

From the repository directory, run:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ in a browser.

## Editing and publishing

1. Update both Estonian and English text in `portfolio.js` when changing translated content.
2. Update project descriptions, technologies and statuses in the project details in `portfolio.js`.
3. Keep the HTML structure in `index.html` and styling in `portfolio.css` in sync with any new features.
4. Keep document links relative so they continue to work under the GitHub Pages project path.
5. Check language switching, themes, mobile navigation, project filters, detail windows, the network diagram, PDF links and the contact form before publishing.
6. Publish reviewed changes to the branch configured for GitHub Pages.

All project descriptions should reflect work that has actually been completed. Projects still under development are labelled accordingly.


## Additional pages

- **Education** (`education.html`): study history, the Rakvere Reaalkool school entry and additional learning.
- **IT links** (`koodilehekulg.html`): the original curated links for Windows setup, Linux, virtualisation, IT terminology, IT news and online courses.
- **Real project screenshots** are used for TrueNAS, Zabbix and Samba AD DC. Hardware, PowerShell and Minecraft remain without images until matching original screenshots are available. Counter-Strike 1.6 intentionally remains without an image.


## Project documentation

Three online documentation pages have been added from my original school work:

- [TrueNAS setup and SMB sharing](documents/truenas.html)
- [Zabbix installation and SNMP monitoring](documents/zabbix.html)
- [Samba AD DC, domain and file sharing](documents/samba-ad-dc.html)

The project card images are real screenshots selected from the corresponding Word documentation. No generated project images are used. Hardware, PowerShell and Minecraft cards are currently left without images until matching original screenshots are available. Counter-Strike 1.6 remains without an image as requested.
