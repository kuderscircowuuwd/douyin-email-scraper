# Douyin Email Scraper
> Douyin Email Scraper is a focused data extraction tool that helps you find public email addresses from Douyin profiles and videos using targeted keywords. It solves the challenge of discovering reliable contact details in the Chinese social media ecosystem, saving time for outreach, research, and growth-focused teams.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>douyin-email-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts publicly available email addresses from Douyin content based on keyword-driven searches.
It helps professionals avoid manual searching and inconsistent results by delivering structured, ready-to-use data.
The tool is built for marketers, founders, researchers, and teams who need scalable access to creator contact information.

### Built for Targeted Outreach
- Searches Douyin profiles and videos using a single, clear keyword
- Filters emails by specific domains for precision targeting
- Collects contextual metadata alongside each email
- Designed to scale from small jobs to large datasets
- Outputs clean, structured data for immediate use

## Features
| Feature | Description |
|----------|-------------|
| Keyword-based discovery | Finds relevant profiles and videos using a focused keyword search. |
| Domain-filtered emails | Extracts only emails that match the domains you define. |
| Profile metadata capture | Collects usernames, titles, descriptions, and source URLs. |
| Direct content links | Provides direct links to Douyin profiles or videos for follow-up. |
| Scalable execution | Handles both small and large extraction jobs efficiently. |
| Structured output | Returns consistent JSON-ready data for easy export and analysis. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| title | Title of the Douyin video or content item. |
| description | Text snippet from the profile or video description. |
| url | Direct link to the Douyin profile or video. |
| email | Extracted email address found in the content. |
| username | Name of the Douyin account associated with the content. |

---
## Example Output

    [
      {
        "title": "Top Dance Moves",
        "description": "Watch DanceMaster's latest moves. Contact: contact@dancemaster.com",
        "url": "https://www.douyin.com/user/DanceMaster",
        "email": "contact@dancemaster.com",
        "username": "DanceMaster"
      }
    ]

---
## Directory Structure Tree

    Douyin Email Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── douyin_search.py
    │   │   ├── email_extractor.py
    │   │   └── content_parser.py
    │   ├── utils/
    │   │   ├── validators.py
    │   │   └── helpers.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Influencer marketers** use it to find creator contact details, so they can launch collaborations faster.
- **Brand outreach teams** use it to build targeted lead lists, so they can improve response rates.
- **Market researchers** use it to analyze creator trends, so they can understand niche communities.
- **Agencies** use it to scale prospecting, so they can support multiple campaigns at once.

---
## FAQs

**What input is required to run the scraper?**
You need a keyword and a list of email domains to filter results. Optional configuration allows you to control execution behavior for larger jobs.

**Does this scraper collect private data?**
No. It only processes publicly available information visible in profiles and content descriptions.

**Can the output be used in other tools?**
Yes. The structured output is compatible with JSON, CSV, and spreadsheet-based workflows.

**Is it suitable for large-scale extraction?**
Yes. The project is designed to scale and remain stable when handling higher volumes of content.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of relevant profiles per run with consistent extraction accuracy.

**Reliability Metric:** Maintains a high success rate across repeated executions with minimal failures.

**Efficiency Metric:** Optimized keyword filtering reduces unnecessary requests and processing time.

**Quality Metric:** Extracted datasets consistently include complete context fields alongside each email.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
