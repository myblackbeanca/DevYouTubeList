# YouTube Data Specifications

> A comprehensive specification for extracting YouTuber information, top videos, analytics, and enabling search/link-passing functionality for external applications.

---

## Table of Contents

1. [Overview](#overview)
2. [Data Models](#data-models)
3. [YouTuber Information](#youtuber-information)
4. [Top Video Data](#top-video-data)
5. [Analytics Specifications](#analytics-specifications)
6. [Search Headers & Filters](#search-headers--filters)
7. [Link Passing API](#link-passing-api)
8. [Data Source Options](#data-source-options)
9. [Implementation Phases](#implementation-phases)

---

## Overview

### Purpose

This specification defines the data structures and methods for:

- **Extracting YouTuber metadata** from channels in the DevYouTubeList
- **Fetching top/popular videos** from each channel
- **Gathering analytics** (views, subscribers, engagement metrics)
- **Enabling search functionality** via structured headers
- **Passing links to external applications** through standardized formats

### Scope

| Feature | Description |
|---------|-------------|
| YouTuber Info | Channel name, description, subscriber count, join date, profile image |
| Top Videos | Most viewed/recent videos, titles, thumbnails, view counts |
| Analytics | Channel growth, video performance, engagement rates |
| Search Headers | Filterable fields for querying channels |
| Link Passing | URL export formats for external app integration |

---

## Data Models

### Channel Object

```json
{
  "channel_id": "string (YouTube channel ID)",
  "channel_name": "string",
  "channel_url": "string (canonical URL)",
  "custom_url": "string (vanity URL if available)",
  "description": "string",
  "country": "string (ISO 3166-1 alpha-2)",
  "language": "string (ISO 639-1)",
  "category": "string (from DevYouTubeList categories)",
  "subcategory": "string (optional)",
  "profile_image_url": "string",
  "banner_image_url": "string",
  "created_at": "ISO 8601 datetime",
  "updated_at": "ISO 8601 datetime",
  "statistics": {
    "subscriber_count": "number",
    "video_count": "number",
    "total_view_count": "number"
  },
  "social_links": [
    {
      "platform": "string",
      "url": "string"
    }
  ],
  "tags": ["string"],
  "is_active": "boolean",
  "last_video_date": "ISO 8601 datetime"
}
```

### Video Object

```json
{
  "video_id": "string",
  "channel_id": "string",
  "title": "string",
  "description": "string",
  "published_at": "ISO 8601 datetime",
  "thumbnail_url": "string",
  "duration": "ISO 8601 duration (PT#H#M#S)",
  "statistics": {
    "view_count": "number",
    "like_count": "number",
    "comment_count": "number"
  },
  "tags": ["string"],
  "category_id": "string (YouTube category)",
  "url": "string"
}
```

### Analytics Object

```json
{
  "channel_id": "string",
  "snapshot_date": "ISO 8601 date",
  "subscribers": {
    "current": "number",
    "change_30d": "number",
    "change_90d": "number"
  },
  "views": {
    "total": "number",
    "change_30d": "number",
    "avg_per_video": "number"
  },
  "engagement": {
    "avg_likes_per_video": "number",
    "avg_comments_per_video": "number",
    "engagement_rate": "number (percentage)"
  },
  "upload_frequency": {
    "videos_last_30d": "number",
    "avg_days_between_uploads": "number"
  }
}
```

---

## YouTuber Information

### Required Fields

| Field | Source | Description |
|-------|--------|-------------|
| `channel_id` | YouTube API / URL parsing | Unique identifier (UC...) |
| `channel_name` | YouTube API | Display name |
| `channel_url` | DevYouTubeList / API | Primary channel URL |
| `subscriber_count` | YouTube API | Public subscriber count |
| `video_count` | YouTube API | Total uploaded videos |
| `description` | YouTube API | Channel about section |
| `category` | DevYouTubeList | Content category classification |
| `language` | DevYouTubeList / API | Primary content language |

### Optional Fields

| Field | Source | Description |
|-------|--------|-------------|
| `custom_url` | YouTube API | Vanity URL (youtube.com/c/name) |
| `profile_image_url` | YouTube API | Channel avatar |
| `banner_image_url` | YouTube API | Channel banner |
| `country` | YouTube API | Channel location |
| `created_at` | YouTube API | Channel creation date |
| `social_links` | YouTube API | External links from about |

### Extraction Methods

#### Method 1: YouTube Data API v3

```
GET https://www.googleapis.com/youtube/v3/channels
Parameters:
  - part: snippet,statistics,brandingSettings,contentDetails
  - id: {channel_id}
  - key: {API_KEY}
```

#### Method 2: Channel ID Resolution

For URLs in format `youtube.com/user/`, `youtube.com/c/`, or `youtube.com/@`:

```
GET https://www.googleapis.com/youtube/v3/channels
Parameters:
  - part: id
  - forUsername: {username}
  - key: {API_KEY}
```

---

## Top Video Data

### Video Retrieval Criteria

| Criteria | Description |
|----------|-------------|
| **Most Viewed** | Top N videos by view count (all time) |
| **Most Recent** | Latest N uploaded videos |
| **Most Engaging** | Top N by engagement rate (likes + comments / views) |
| **Trending** | Videos with highest view velocity in last 7 days |

### Top Videos Query

```
GET https://www.googleapis.com/youtube/v3/search
Parameters:
  - part: snippet
  - channelId: {channel_id}
  - order: viewCount | date | relevance
  - maxResults: 10
  - type: video
  - key: {API_KEY}
```

### Video Details Query

```
GET https://www.googleapis.com/youtube/v3/videos
Parameters:
  - part: snippet,statistics,contentDetails
  - id: {video_id1},{video_id2},...
  - key: {API_KEY}
```

### Output Format

```json
{
  "channel_id": "UCxxxxxxx",
  "top_videos": {
    "by_views": [
      {
        "video_id": "string",
        "title": "string",
        "view_count": "number",
        "published_at": "datetime",
        "url": "https://youtube.com/watch?v={video_id}"
      }
    ],
    "by_recent": [...],
    "by_engagement": [...]
  }
}
```

---

## Analytics Specifications

### Metrics to Track

#### Channel-Level Metrics

| Metric | Calculation | Update Frequency |
|--------|-------------|------------------|
| Subscriber Count | Direct from API | Daily |
| Subscriber Growth | (current - previous) / previous * 100 | Weekly |
| Total Views | Direct from API | Daily |
| Average Views/Video | total_views / video_count | Weekly |
| Upload Frequency | videos in period / days in period | Weekly |
| Channel Age | now - created_at | Static |

#### Video-Level Metrics

| Metric | Calculation | Update Frequency |
|--------|-------------|------------------|
| View Count | Direct from API | Daily |
| Like Ratio | likes / views * 100 | Daily |
| Comment Rate | comments / views * 100 | Daily |
| Engagement Rate | (likes + comments) / views * 100 | Daily |
| View Velocity | views / days_since_published | Daily |

### Analytics Snapshot Schema

```json
{
  "snapshots": [
    {
      "date": "2024-01-15",
      "channel_id": "UCxxxxx",
      "subscribers": 150000,
      "total_views": 25000000,
      "video_count": 450
    }
  ],
  "computed_metrics": {
    "growth_rate_30d": 2.5,
    "avg_views_per_video": 55555,
    "engagement_score": 4.2
  }
}
```

### Historical Data Storage

```
/data
  /snapshots
    /2024-01-15.json
    /2024-01-22.json
  /channels
    /{channel_id}.json
```

---

## Search Headers & Filters

### Searchable Fields

| Header | Type | Description | Example |
|--------|------|-------------|---------|
| `name` | string | Channel name (fuzzy match) | "Traversy" |
| `category` | enum | Content category | "tutorial" |
| `language` | string | ISO 639-1 code | "en", "es" |
| `min_subscribers` | number | Minimum subscriber count | 10000 |
| `max_subscribers` | number | Maximum subscriber count | 1000000 |
| `tags` | array | Content tags | ["react", "javascript"] |
| `is_active` | boolean | Active in last 6 months | true |
| `country` | string | ISO country code | "US" |
| `sort_by` | enum | Sort field | "subscribers", "views" |
| `sort_order` | enum | Sort direction | "asc", "desc" |

### Search Query Format

```json
{
  "query": {
    "name": "string (optional)",
    "category": ["tutorial", "informational"],
    "language": ["en"],
    "tags": ["javascript", "web development"],
    "min_subscribers": 10000,
    "is_active": true
  },
  "sort": {
    "field": "subscribers",
    "order": "desc"
  },
  "pagination": {
    "page": 1,
    "per_page": 20
  }
}
```

### Search Response Format

```json
{
  "results": [
    {
      "channel_id": "string",
      "channel_name": "string",
      "channel_url": "string",
      "category": "string",
      "subscriber_count": "number",
      "relevance_score": "number"
    }
  ],
  "meta": {
    "total_count": 150,
    "page": 1,
    "per_page": 20,
    "total_pages": 8
  }
}
```

### Category Enum Values

Based on current DevYouTubeList structure:

```
- tutorial
- informational
- live_coding
- game_development
- software_entertainment
- competitive_programming
- interview_preparation
- ai_ml
- up_and_coming
- retired
```

---

## Link Passing API

### Export Formats

#### Format 1: Simple URL List

```
https://youtube.com/channel/UC1
https://youtube.com/channel/UC2
https://youtube.com/channel/UC3
```

#### Format 2: JSON Export

```json
{
  "export_date": "2024-01-15T10:30:00Z",
  "source": "DevYouTubeList",
  "channels": [
    {
      "name": "Channel Name",
      "url": "https://youtube.com/channel/UCxxxx",
      "category": "tutorial"
    }
  ]
}
```

#### Format 3: CSV Export

```csv
name,url,category,subscribers,language
"Traversy Media","https://youtube.com/user/TechGuyWeb","tutorial",2000000,"en"
"Fireship","https://youtube.com/channel/UCsBjURrPoezykLs9EqgamOA","tutorial",2500000,"en"
```

#### Format 4: OPML (for RSS readers)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="2.0">
  <head>
    <title>DevYouTubeList Export</title>
  </head>
  <body>
    <outline text="Tutorial" title="Tutorial">
      <outline type="rss" text="Traversy Media"
        xmlUrl="https://www.youtube.com/feeds/videos.xml?channel_id=UCxxxx"/>
    </outline>
  </body>
</opml>
```

### Deep Link Formats

| Target App | URL Scheme | Example |
|------------|------------|---------|
| YouTube App | `vnd.youtube://channel/{id}` | `vnd.youtube://channel/UCxxxxxxx` |
| YouTube Web | `https://youtube.com/channel/{id}` | Standard URL |
| RSS Reader | `https://youtube.com/feeds/videos.xml?channel_id={id}` | RSS feed URL |
| Custom App | `myapp://import?url={encoded_url}` | App-specific scheme |

### Webhook Integration

```json
{
  "webhook_url": "https://external-app.com/api/import",
  "payload": {
    "type": "channel_list",
    "data": [...],
    "metadata": {
      "source": "DevYouTubeList",
      "filter_applied": {...},
      "timestamp": "ISO 8601"
    }
  },
  "headers": {
    "Authorization": "Bearer {token}",
    "Content-Type": "application/json"
  }
}
```

---

## Data Source Options

### Option 1: YouTube Data API v3

| Pros | Cons |
|------|------|
| Official, reliable | Quota limits (10,000 units/day) |
| Real-time data | Requires API key |
| Full feature access | Rate limiting |

**Quota Costs:**
- channels.list: 1 unit
- search.list: 100 units
- videos.list: 1 unit

### Option 2: Third-Party APIs

| Service | Description |
|---------|-------------|
| Social Blade | Historical analytics, growth tracking |
| VidIQ | Keyword research, trending data |
| TubeBuddy | SEO metrics, optimization data |

### Option 3: RSS Feeds

```
https://www.youtube.com/feeds/videos.xml?channel_id={CHANNEL_ID}
```

**Provides:** Recent videos, titles, descriptions, publish dates
**Limitations:** No statistics, last 15 videos only

### Option 4: Static Data + Periodic Updates

- Store channel data in JSON/YAML files
- Run scheduled updates (GitHub Actions)
- Cache responses to reduce API calls

---

## Implementation Phases

### Phase 1: Data Structure Setup

- [ ] Create JSON schema files for data models
- [ ] Set up `/data` directory structure
- [ ] Parse existing README.md to extract channel URLs
- [ ] Generate initial channel_id mapping

**Deliverables:**
- `schema/channel.json`
- `schema/video.json`
- `schema/analytics.json`
- `data/channels.json`

### Phase 2: Data Collection Pipeline

- [ ] Implement YouTube API integration
- [ ] Build channel data fetcher
- [ ] Build video data fetcher
- [ ] Create rate-limiting wrapper
- [ ] Set up error handling/retry logic

**Deliverables:**
- API integration script
- Data fetcher modules
- Initial data population

### Phase 3: Analytics & Tracking

- [ ] Implement snapshot collection
- [ ] Build metrics calculation engine
- [ ] Set up scheduled data updates (cron/GitHub Actions)
- [ ] Create historical data storage

**Deliverables:**
- Analytics calculation module
- GitHub Action workflow
- Historical data archive

### Phase 4: Search Implementation

- [ ] Build search index from channel data
- [ ] Implement filter/query engine
- [ ] Create search API endpoints
- [ ] Add pagination support

**Deliverables:**
- Search module
- Query parser
- API documentation

### Phase 5: Export & Integration

- [ ] Implement export formats (JSON, CSV, OPML)
- [ ] Build link generation utilities
- [ ] Create webhook dispatcher
- [ ] Document integration methods

**Deliverables:**
- Export modules
- Integration documentation
- Sample webhook handlers

---

## File Structure (Proposed)

```
DevYouTubeList/
├── README.md                    # Existing curated list
├── YOUTUBE_DATA_SPECS.md        # This specification
├── schema/
│   ├── channel.schema.json      # Channel JSON Schema
│   ├── video.schema.json        # Video JSON Schema
│   └── analytics.schema.json    # Analytics JSON Schema
├── data/
│   ├── channels.json            # All channel metadata
│   ├── videos/
│   │   └── {channel_id}.json    # Top videos per channel
│   └── snapshots/
│       └── {date}.json          # Daily analytics snapshots
├── scripts/
│   ├── fetch_channels.py        # Channel data fetcher
│   ├── fetch_videos.py          # Video data fetcher
│   ├── calculate_analytics.py   # Analytics processor
│   └── export.py                # Export utilities
└── .github/
    └── workflows/
        ├── check-links.yml      # Existing link checker
        └── update-data.yml      # Scheduled data updates
```

---

## API Key Requirements

To use YouTube Data API v3:

1. Create a project in [Google Cloud Console](https://console.cloud.google.com/)
2. Enable YouTube Data API v3
3. Create API credentials (API Key)
4. Store key securely (environment variable / GitHub secret)

**Environment Variable:**
```bash
YOUTUBE_API_KEY=your_api_key_here
```

**GitHub Secret:**
```yaml
env:
  YOUTUBE_API_KEY: ${{ secrets.YOUTUBE_API_KEY }}
```

---

## Conclusion

This specification provides a comprehensive framework for:

1. **Structured data models** for channels, videos, and analytics
2. **Multiple data source options** with trade-offs analysis
3. **Searchable headers** with flexible query capabilities
4. **Export formats** for integration with external applications
5. **Phased implementation plan** for gradual rollout

The goal is to transform DevYouTubeList from a static markdown document into a queryable, data-rich resource that can integrate with other applications while maintaining the community-driven curation model.

---

*Last Updated: January 2026*
*Version: 1.0.0*
