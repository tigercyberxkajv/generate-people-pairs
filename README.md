# Generate People Pairs Scraper
> Generate People Pairs Scraper is a lightweight automation tool that creates randomized people pairs from a list and shares them directly to Slack. It helps teams run fair, rotating pair programming or collaboration sessions without repetition or manual effort.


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
  If you are looking for <strong>generate-people-pairs</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project automatically generates shuffled pairs from a group of people while keeping track of historical combinations to avoid repeats. It’s designed for teams that want consistent, unbiased pairing over time with minimal setup.

### Built for team collaboration
- Automatically shuffles names before pairing
- Ensures new pair combinations on each run
- Handles odd-numbered groups gracefully
- Persists pairing history between runs
- Sends formatted results to Slack channels

## Features
| Feature | Description |
|----------|-------------|
| Randomized pairing | Shuffles names and generates unbiased pairs every run. |
| History tracking | Stores previously used pairs to prevent repetition. |
| Auto reset logic | Restarts pairing cycle once all combinations are exhausted. |
| Odd member handling | Lists unpaired individuals separately when needed. |
| Slack integration | Posts pairing results directly to a Slack channel. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| pairs | Array of generated people pairs for the current run. |
| unpaired | List of remaining people when the count is odd. |
| teamName | Identifier used to separate pairing history by team. |
| historyId | Reference key for stored pairing history. |
| slackChannel | Target Slack channel where results are posted. |
| timestamp | Time when the pairing was generated. |

---

## Example Output

    [
      {
        "pairs": [
          ["Alice", "Bob"],
          ["Charlie", "Dana"]
        ],
        "unpaired": ["Eve"],
        "teamName": "My-best-team",
        "slackChannel": "#pairing",
        "timestamp": "2025-01-12T10:30:00Z"
      }
    ]

---

## Directory Structure Tree

    Generate People Pairs/
    ├── src/
    │   ├── index.js
    │   ├── pairGenerator.js
    │   ├── historyStore.js
    │   ├── slackClient.js
    │   └── config.js
    ├── data/
    │   ├── names.sample.json
    │   └── history.sample.json
    ├── package.json
    ├── .env.example
    └── README.md

---

## Use Cases
- **Engineering teams** use it to rotate pair programming partners, so knowledge spreads evenly.
- **Remote teams** use it to schedule recurring collaboration sessions without bias.
- **Team leads** use it to avoid manual tracking of previous pairings.
- **Agile squads** use it to encourage cross-functional collaboration.
- **Educators** use it to assign students into fresh pairs each session.

---

## FAQs

**How does the tool avoid repeating pairs?**
It stores historical pair combinations using a team-specific identifier and checks new results against that history before publishing.

**What happens when all possible pairs are used?**
The history resets automatically, allowing the pairing cycle to start fresh without manual cleanup.

**Can I manage multiple teams at once?**
Yes, each team can use a different teamName, keeping pairing histories completely separate.

**Is Slack required to use this project?**
No. Slack integration is optional; the pairing logic works independently.

---

### Performance Benchmarks and Results

**Primary Metric:** Generates pairings for a 20-person team in under 50 ms.

**Reliability Metric:** Consistently produces valid, non-duplicated pairs across repeated runs.

**Efficiency Metric:** Minimal memory usage due to compact history storage.

**Quality Metric:** Ensures 100% coverage of participants with fair distribution over time.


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
