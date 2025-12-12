# CoinMarketCap Historical Prices Scraper
> A practical tool for collecting historical cryptocurrency price data from CoinMarketCap in a clean, structured format. It helps analysts, developers, and researchers track crypto market movements over time and turn raw price history into actionable insights.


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
  If you are looking for <strong>coinmarketcap-historical-prices-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The CoinMarketCap Historical Prices Scraper extracts time-based price data for selected cryptocurrencies, including market metrics that matter for analysis.
It solves the problem of manually collecting and normalizing historical crypto prices.
This project is built for traders, data analysts, developers, and anyone studying crypto market trends.

### Market Data Collection at Scale
- Retrieves historical open, high, low, close, volume, and market capitalization data
- Supports multiple cryptocurrencies in a single run
- Allows flexible time range selection for short- and long-term analysis
- Outputs clean, structured JSON suitable for analytics pipelines

## Features
| Feature | Description |
|----------|-------------|
| Multi-Currency Support | Collect historical price data for several cryptocurrencies in one execution. |
| Flexible Time Ranges | Extract data for 1 day, 7 days, 1 month, or 1 year periods. |
| Structured JSON Output | Delivers analysis-ready data with consistent fields and timestamps. |
| Market Metrics Included | Captures price, volume, and market capitalization for deeper insights. |
| Lightweight Execution | Designed for fast data collection with minimal configuration. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| coin | Name of the cryptocurrency. |
| range | Selected historical time range. |
| link | Source URL of the cryptocurrency page. |
| timestamp | ISO timestamp of the recorded price point. |
| price | Recorded price at the given timestamp. |
| high | Highest price within the interval. |
| low | Lowest price within the interval. |
| volume | Trading volume at that time. |
| marketCap | Market capitalization value. |

---
## Example Output

    {
      "coin": "Bitcoin",
      "range": "7D",
      "link": "https://coinmarketcap.com/currencies/bitcoin/",
      "prices": [
        {
          "timestamp": "2025-02-12T18:20:00.000Z",
          "price": 96977.1402495459,
          "high": 96977.1402495459,
          "low": 96977.1402495459,
          "volume": 47639567832.69,
          "marketCap": 1922406265468.8416
        },
        {
          "timestamp": "2025-02-12T18:35:00.000Z",
          "price": 96679.02236592582,
          "high": 96679.02236592582,
          "low": 96679.02236592582,
          "volume": 49366403528.76,
          "marketCap": 1916496587313.3008
        }
      ]
    }

---
## Directory Structure Tree

    CoinMarketCap Historical Prices Scraper/
    ├── src/
    │   ├── index.js
    │   ├── scraper/
    │   │   ├── priceFetcher.js
    │   │   └── dataParser.js
    │   ├── config/
    │   │   └── settings.example.json
    │   └── utils/
    │       └── timeRanges.js
    ├── data/
    │   ├── inputs.sample.json
    │   └── output.sample.json
    ├── package.json
    ├── package-lock.json
    └── README.md

---
## Use Cases
- **Crypto traders** use it to analyze historical price movements, so they can refine entry and exit strategies.
- **Market analysts** use it to study long-term crypto trends, enabling better forecasting models.
- **Developers** integrate it into data pipelines to power dashboards and analytics tools.
- **Researchers** rely on it for consistent historical datasets used in financial studies.
- **Investors** use it to validate market behavior before making allocation decisions.

---
## FAQs
**Can I extract data for multiple cryptocurrencies at once?**
Yes, the scraper supports multiple cryptocurrencies in a single run, returning structured results for each.

**What time ranges are supported?**
You can extract data for predefined ranges such as 1 day, 7 days, 1 month, and 1 year.

**Is the output suitable for analytics tools?**
Absolutely. The JSON output is structured and consistent, making it easy to import into databases, notebooks, or visualization tools.

**Does it include market capitalization and volume?**
Yes, each price entry includes volume and market capitalization alongside price data.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes historical price points with an average throughput of several hundred records per minute per currency.

**Reliability Metric:** Maintains a high success rate across repeated runs with consistent data structure.

**Efficiency Metric:** Uses lightweight processing to minimize memory usage during data extraction.

**Quality Metric:** Delivers complete datasets with aligned timestamps and accurate market metrics suitable for financial analysis.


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
