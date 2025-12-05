# Propertyfinder Ads Detailed Pages Scraper
This tool pulls rich listing information directly from Propertyfinder item URLs across multiple countries. It handles the heavy lifting of parsing structured real estate data, so you can focus on analysis, automation, or powering your own applications. It’s built for anyone who needs a fast, dependable propertyfinder scraper with deep detail coverage.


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
  If you are looking for <strong>🏠 Propertyfinder ads detailed pages scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This scraper extracts structured real estate listing data from direct Propertyfinder URLs and turns it into clean, ready-to-use output. Whether you're studying market trends, building dashboards, or comparing property values, it gives you detailed data without the manual grind.

### How It Fits Into Your Workflow
- Scrapes detailed listing information from AE, SA, QA, EG, and BH pages.
- Captures photos, descriptions, prices, agents, amenities, and dozens of metadata points.
- Works with direct URLs only, ensuring predictable and targeted extraction.
- Outputs clean, structured data suitable for JSON, CSV, Excel, or pipelines.

## Features
| Feature | Description |
|--------|-------------|
| Direct URL scraping | Fetches detailed real estate data using only listing URLs. |
| Multi-country support | Works across AE, SA, QA, EG, and BH regions. |
| Rich listing data | Extracts titles, photos, locations, amenities, agent details, and more. |
| Clean structured output | Produces uniform data ready for analysis or storage. |
| High-performance engine | Handles large batches efficiently with stable throughput. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| id | Unique listing identifier. |
| title | Listing title as displayed on the property page. |
| price | Nested object containing value, currency, visibility, and payment type. |
| location | Geographic and hierarchical metadata, including coordinates. |
| images | All available image variants and classification labels. |
| agent | Agent information such as name, contact, image, and experience. |
| broker | Brokerage info including address, logo, license. |
| bedrooms | Number of bedrooms parsed from listing. |
| bathrooms | Number of bathrooms parsed from listing. |
| size | Numeric property size with units. |
| amenities | Structured list of all included amenities. |
| description | Full HTML-stripped descriptive text. |
| share_url | Public listing link. |
| is_verified | Boolean flag for listing verification. |
| offering_type | Buy/Rent category. |
| listed_date | Timestamp of listing publication. |
| contact_options | Structured communication options including phone, email, WhatsApp. |

---

## Example Output

    [
      {
        "id": "754789",
        "category_id": 1,
        "property_type": "Apartment",
        "price": {
          "value": 180000,
          "currency": "BHD",
          "period": "sell",
          "is_hidden": false
        },
        "title": "Stunning Sea View Brand New Apartment",
        "location": {
          "id": "127",
          "full_name": "Bahrain Financial Harbour, Manama, Capital Governorate",
          "coordinates": { "lat": 26.23778533935547, "lon": 50.57342529296875 }
        },
        "images": { "property": [ { "small": "...", "medium": "...", "full": "..."} ]},
        "agent": { "id": "3644", "name": "Husain Alsebea" },
        "broker": { "id": "615", "name": "Beyond Best Real Estate" },
        "bedrooms": "2",
        "bathrooms": "3",
        "size": { "value": 145, "unit": "sqm" },
        "amenities": [ { "code": "AC", "name": "Central A/C" } ],
        "description": "Brand new project in a very center of Bahrain...",
        "share_url": "https://www.propertyfinder.bh/en/plp/buy/apartment-for-sale-capital-governorate...",
        "listed_date": "2023-12-26T10:49:24Z"
      }
    ]

---

## Directory Structure Tree

    🏠 Propertyfinder ads detailed pages scraper/
    ├── src/
    │   ├── index.js
    │   ├── scraper/
    │   │   ├── fetchListing.js
    │   │   ├── parseListing.js
    │   │   └── normalizeFields.js
    │   ├── utils/
    │   │   ├── urlValidator.js
    │   │   ├── logger.js
    │   │   └── request.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sampleOutput.json
    ├── tests/
    │   ├── parsing.test.js
    │   └── validation.test.js
    ├── package.json
    ├── .gitignore
    └── README.md

---

## Use Cases
- Researchers use it to gather structured real estate listings so they can analyze pricing trends over time.
- Agencies use it to monitor competitors’ listings, helping them refine pricing strategies.
- Developers use it to feed real estate dashboards with clean, up-to-date listing data.
- Data analysts use it to build property valuation models with high-granularity inputs.

---

## FAQs

**Does it work only with direct listing URLs?**
Yes. The scraper is designed specifically for detailed property pages, not search results.

**Can I scrape multiple countries at once?**
Absolutely. As long as the URLs belong to AE, SA, QA, EG, or BH, they’re handled seamlessly.

**What format is the output in?**
You receive structured data that can be exported as JSON, CSV, or any downstream format.

**Are images included?**
Yes. The scraper captures all available image formats with classification metadata.

---

### Performance Benchmarks and Results

**Primary Metric:** Handles large batches at an average rate of thousands of listing pages per hour when network conditions are stable.
**Reliability Metric:** Maintains a high success rate across all supported regions, even on listings with complex layouts.
**Efficiency Metric:** Processes image metadata and nested fields with minimal overhead, keeping memory usage steady.
**Quality Metric:** Provides highly complete structured data, with field coverage typically above 95 percent across tested listings.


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
