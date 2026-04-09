# Twitter / X Scraper

> Extract tweets, user profiles, followers, and engagement data from Twitter (X)

[![Try on Apify](https://img.shields.io/badge/Try_on-Apify_Store-00C853?style=for-the-badge)](https://apify.com/thirdwatch)
[![Website](https://img.shields.io/badge/Website-thirdwatch.dev-000?style=for-the-badge)](https://thirdwatch.dev)

## What it does

Scrapes Twitter/X for tweets, user profiles, and engagement metrics. Extracts tweet text, likes, retweets, replies, hashtags, media, and user follower data. Supports keyword search, user timeline scraping, and hashtag monitoring. Ideal for social media analytics and brand monitoring.

## Output fields

| Field | Type | Description |
|-------|------|-------------|
| text | String | Tweet text content |
| author | String | Twitter username |
| authorName | String | Display name |
| likes | Number | Like count |
| retweets | Number | Retweet count |
| replies | Number | Reply count |
| views | Number | View/impression count |
| hashtags | Array | Hashtags used |
| media | Array | Image/video URLs |
| createdAt | String | Tweet timestamp |
| isVerified | Boolean | Verified/blue check account |
| url | String | Direct tweet URL |

## Input parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| queries | Array | Search keywords or hashtags |
| usernames | Array | Twitter usernames for timeline scraping |
| maxResults | Number | Maximum tweets per query |
| dateFrom | String | Start date filter |
| dateTo | String | End date filter |

## Example output

```json
{
  "text": "Just launched our new AI product! Check it out at...",
  "author": "elonmusk",
  "authorName": "Elon Musk",
  "likes": 245000,
  "retweets": 32000,
  "replies": 18500,
  "views": 52000000,
  "hashtags": ["AI", "innovation"],
  "media": ["https://pbs.twimg.com/media/..."],
  "createdAt": "2026-04-08T14:30:00Z",
  "isVerified": true,
  "url": "https://x.com/elonmusk/status/..."
}
```

## Pricing

| Plan | Price |
|------|-------|
| Pay per result | $0.002/result |
| Free tier | Available on Apify |

## Use cases

- Social media monitoring and brand tracking
- Influencer research and engagement analysis
- Trend detection and hashtag monitoring
- Political and public opinion analysis
- Competitive social media intelligence
- Content strategy and viral post research

## Getting started

1. Go to the [Apify Store](https://apify.com/thirdwatch)
2. Find the **Twitter / X Scraper**
3. Enter search keywords, hashtags, or usernames
4. Run and download results as JSON, CSV, or Excel

## Related scrapers by Thirdwatch

- [IMDb Scraper](https://github.com/thirdwatch-dev/imdb-scraper) -- Movie and TV data
- [Trustpilot Scraper](https://github.com/thirdwatch-dev/trustpilot-scraper) -- Reviews
- [Google Maps Scraper](https://github.com/thirdwatch-dev/google-maps-scraper) -- Business data
- [LinkedIn Jobs Scraper](https://github.com/thirdwatch-dev/linkedin-jobs-scraper) -- Professional jobs
- [Amazon Scraper](https://github.com/thirdwatch-dev/amazon-scraper) -- Product data

## About Thirdwatch

[Thirdwatch](https://thirdwatch.dev) builds production-ready web scraping APIs. 18 scrapers for jobs, e-commerce, reviews, social media, and business data.

## License

MIT
