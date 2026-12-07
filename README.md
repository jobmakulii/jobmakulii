<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Hi%2C%20I'm%20JOB%20MAKULII&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Systematic%20Trader%20%C2%B7%20Developer%20%C2%B7%20Designer&descAlignY=58&descSize=18" width="100%" alt="header"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=36BCF7&center=true&vCenter=true&width=680&lines=Building+trading+bots+and+Discord+tools;cTrader+cBots+%7C+MQL5+EAs+%7C+Python;Designing+clean+interfaces+and+brands;Backtest+it.+Break+it.+Ship+it." alt="Typing SVG" />
</a>

<br/>

![Profile views](https://komarev.com/ghpvc/?username=jobmakulii&label=Profile%20views&color=2c5364&style=flat-square)
![Followers](https://img.shields.io/github/followers/jobmakulii?label=Followers&style=flat-square&color=203a43)
![Stars](https://img.shields.io/github/stars/jobmakulii?label=Stars&style=flat-square&color=0f2027)

</div>

---

## 👋 About me

I'm **Makulii**, a systematic trader and developer based in Kenya. I build the full path from market idea to live execution: the rules, the backtests, the risk limits, the automation, and the Discord tooling that keeps it all visible.

- 🤖 Building **MetaEq** — one cTrader cBot running nine independent strategies with a shared risk guard and crash-safe state.
- 📅 Maintaining **[forex-discord-bot](https://github.com/jobmakulii/forex-discord-bot)** — ForexFactory calendar alerts, T-0 releases and digests, localized in every Discord member's timezone.
- 🛡️ Building **GuardRails** — an MT5 Discord bot that enforces daily loss caps, position limits and fixed-risk sizing in code.
- 📡 Running a private cTrader → Discord alert engine for combined CISD + projection setups on M5 and M15.
- 📈 Trading **NAS100, XAUUSD and USDJPY**; porting systems between **cTrader (C#)** and **MQL5**.
- 🎨 Designing brands, interfaces and visuals as **MWITAH DESIGNS**.

---

## 🛠️ Tech stack

<div align="center">

**Trading & backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![MQL5](https://img.shields.io/badge/MQL5-2C5364?style=for-the-badge&logoColor=white)
![Pine Script](https://img.shields.io/badge/Pine%20Script-131722?style=for-the-badge&logo=tradingview&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Platforms & tools**

![cTrader](https://img.shields.io/badge/cTrader-00A3E0?style=for-the-badge&logoColor=white)
![MetaTrader 5](https://img.shields.io/badge/MetaTrader%205-0D1B2A?style=for-the-badge&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Photoshop](https://img.shields.io/badge/Photoshop-31A8FF?style=for-the-badge&logo=adobephotoshop&logoColor=white)
![Illustrator](https://img.shields.io/badge/Illustrator-FF9A00?style=for-the-badge&logo=adobeillustrator&logoColor=white)

</div>

---

## 🚀 Featured project

<div align="center">

### 📅 forex-discord-bot

**ForexFactory economic-calendar alerts for Discord — scheduled in UTC, delivered in each member's local time.**

</div>

Most calendar bots get timezones wrong. ForexFactory renders event times in the requester's timezone, which is useless for scheduled alerts. This bot reads the official weekly JSON feed and its explicit UTC offsets, with an in-tree HTML fallback for dates outside the current week.

| | |
|---|---|
| **Stack** | Python 3.10+ · discord.py · curl_cffi · BeautifulSoup |
| **Alerts** | Pre-event reminders at T-60/T-15 · release alert at T-0 · post-release actual-vs-forecast summary |
| **Digests** | Daily digest and weekly week-ahead digest at per-server times |
| **Commands** | `/calendar` · `/next` · `/week` · `/pairs` · `/setup` · `/settings` · `/test` |
| **Delivery** | Multi-server settings, Discord timestamps, no privileged intents |

```text
ForexFactory  ──►  UTC calendar  ──►  scheduler  ──►  Discord
                                       ├─ T-60 / T-15 reminders
                                       ├─ T-0 release
                                       └─ daily / weekly digest
```

<div align="center">

[**View the repository →**](https://github.com/jobmakulii/forex-discord-bot)

</div>

---

## 📊 GitHub stats

<div align="center">

<img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=jobmakulii&theme=github_dark&bg_color=0f2027" alt="GitHub profile summary"/>

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=jobmakulii&theme=github_dark&bg_color=0f2027" alt="GitHub stats"/>
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=jobmakulii&theme=github_dark&bg_color=0f2027" alt="Top languages by repository"/>

<br/>

<img width="70%" src="https://streak-stats.demolab.com/?user=jobmakulii&theme=github-dark&hide_border=true&background=0f2027" alt="GitHub streak"/>

</div>

---

## 🧭 How I approach trading systems

- **Test honestly.** Out-of-sample and walk-forward results beat a pretty equity curve.
- **Protect first.** Risk limits, profit locks and duplicate-entry guards come before new features.
- **Keep it independent.** Each strategy runs on its own rules and shared limits cap the total exposure.
- **Match the original.** A port is only done when it behaves like the source.

---

## 📫 Let's connect

<div align="center">

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jobmwitah@gmail.com)
[![Twitter](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/jobmakulii)

<br/>

> *Trading involves risk. Everything here is for education and personal research, not financial advice.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" width="100%" alt="footer"/>

</div>
