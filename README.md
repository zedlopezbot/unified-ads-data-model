# Unified Ads Data Model Skill

Provides a unified data model and cross-platform analytics for Google Ads, LinkedIn Ads, and Microsoft Advertising.

## 🚀 Capabilities

### Unified Data Schema
- **Normalized data model** across all platforms
- **Entity mappings** between platforms (campaigns, ads, keywords)
- **Metric normalization** (e.g., "Clicks" vs "clicks" vs "clicks_count")
- **Platform-specific translations** handled automatically

### Cross-Platform Queries
- Write unified queries that work across platforms
- Translate GAQL/LinkedIn/Microsoft queries between languages
- Aggregate data from multiple platforms
- Generate platform-specific queries from unified syntax

### BigQuery Integration
- Unified BigQuery schema with platform partitioning
- Automated INSERT statements for each platform
- Cross-platform reporting queries
- Time-series analysis support
- Optimized for large datasets

### Data Synchronization
- Platform → Unified data normalization
- Unified → Platform query generation
- Cross-platform ROAS comparison
- Performance benchmarking

## 📝 Usage

### Unified Query Example
```
"Generate a query to get campaign performance across
Google Ads, LinkedIn, and Microsoft for the last 30 days"
```

### Cross-Platform Comparison
```
"Create a report comparing ROAS across all advertising
platforms for Q4 2025"
```

### BigQuery Schema
```
"Generate a BigQuery schema for unified ads data with
platform partitioning and daily metrics"
```

### Platform Translation
```
"Translate this GAQL query to LinkedIn Ads Query Language"
```

## 🎯 Supported Platforms

### Google Ads (via google-ads-expert)
- All campaign types (Search, Display, Video, Shopping, Performance Max)
- GAQL query language
- Google Ads API v18

### LinkedIn Ads (via linkedin-ads-expert)
- Sponsored Content, Message Ads, Dynamic Ads
- LinkedIn Query Language
- LinkedIn Marketing API

### Microsoft Advertising (via microsoft-ads-expert)
- Search, Shopping, Audience campaigns
- Microsoft Advertising queries
- Microsoft Advertising API

## 📊 Unified Entities

### Core Entities
- **Campaign**: Unified campaign representation
- **AdGroup**: Unified ad group representation
- **Ad**: Unified ad representation
- **Metrics**: Standardized metrics across platforms
- **Report**: Unified report structure

### Entity Mappings
| Unified Entity | Google Ads | LinkedIn Ads | Microsoft Advertising |
|----------------|------------|--------------|----------------------|
| Campaign | campaign | campaign | campaign |
| Ad Group | ad_group | creative | ad_group |
| Keyword | keyword | NA | keyword |
| Impression | impressions | impressions | impressions |
| Clicks | clicks | clicks | clicks |
| Conversions | conversions | conversions | conversions |

### Unified Metrics

#### Engagement Metrics
- Impressions
- Clicks
- CTR (Click-Through Rate)
- CPC (Cost Per Click)
- CPM (Cost Per Mille)
- Engagement Rate

#### Conversion Metrics
- Conversions
- Cost Per Conversion
- Conversion Rate
- Conversion Value
- View-Through Conversions

#### Revenue & ROI
- Revenue
- ROAS (Return on Ad Spend)
- Average Order Value
- Cost Per Acquisition (CPA)

#### Quality Metrics
- Quality Score (Google)
- Ad Relevance (Google)
- Expected CTR (Google)

## 🔄 Workflow

### Cross-Platform Reporting

1. **Define Query**
   - Select platforms to include
   - Specify metrics and dimensions
   - Set date range and filters

2. **Generate Platform Queries**
   - Translate unified query to platform-specific syntax
   - Apply platform-specific optimizations
   - Handle platform-specific metric differences

3. **Normalize Data**
   - Convert platform responses to unified format
   - Normalize metric names and values
   - Handle missing or null values

4. **Aggregate Results**
   - Combine data from all platforms
   - Calculate cross-platform metrics
   - Generate insights and comparisons

### BigQuery Integration

1. **Create Unified Schema**
   - Define table structure with platform partitioning
   - Include all unified metrics and dimensions
   - Optimize for query performance

2. **Generate INSERT Statements**
   - Create platform-specific INSERT scripts
   - Map platform fields to unified schema
   - Handle data type conversions

3. **Cross-Platform Queries**
   - Write unified SQL queries
   - Query across platform partitions
   - Aggregate and analyze data

## 🔗 Entity Translation

### Google Ads → Unified
```
google_ads_campaign.campaign_name → unified_campaign.name
google_ads_campaign.impressions → unified_metrics.impressions
google_ads_campaign.cost_micros → unified_metrics.cost / 1000000
```

### LinkedIn Ads → Unified
```
linked_in_campaign.campaignName → unified_campaign.name
linked_in_campaign.impressions → unified_metrics.impressions
linked_in_campaign.costInUsd → unified_metrics.cost
```

### Microsoft Advertising → Unified
```
microsoft_ads_campaign.Name → unified_campaign.name
microsoft_ads_campaign.Impressions → unified_metrics.impressions
microsoft_ads_campaign.Spend → unified_metrics.cost
```

## 🔗 Query Translation

### GAQL → LinkedIn QL → Microsoft Advertising

**Unified Query:**
```
SELECT campaign_name, impressions, clicks, cost, conversions
FROM campaign
WHERE date BETWEEN '2025-12-01' AND '2025-12-31'
```

**Google Ads (GAQL):**
```
SELECT campaign.name,
       metrics.impressions,
       metrics.clicks,
       metrics.cost_micros,
       metrics.conversions
FROM campaign
WHERE segments.date BETWEEN '2025-12-01' AND '2025-12-31'
```

**LinkedIn Ads:**
```
SELECT campaign.name,
       impressions,
       clicks,
       costInUsd,
       conversions
FROM campaign
WHERE date BETWEEN 20251201 AND 20251231
```

**Microsoft Advertising:**
```
SELECT CampaignName,
       Impressions,
       Clicks,
       Spend,
       Conversions
FROM CampaignPerformanceReport
WHERE Date >= '2025-12-01' AND Date <= '2025-12-31'
```

## 🗄️ BigQuery Schema

### Unified Campaigns Table
```sql
CREATE TABLE `project.dataset.unified_campaigns` (
  campaign_id STRING,
  campaign_name STRING,
  platform STRING,
  date DATE,
  impressions INT64,
  clicks INT64,
  cost FLOAT64,
  conversions FLOAT64,
  revenue FLOAT64,
  roas FLOAT64,
  ctr FLOAT64,
  cpc FLOAT64,
  cpa FLOAT64
)
PARTITION BY date
CLUSTER BY platform
```

### Platform Partitioning
- `platform = 'google_ads'` for Google Ads data
- `platform = 'linkedin_ads'` for LinkedIn Ads data
- `platform = 'microsoft_ads'` for Microsoft Advertising data

## 🔐 Notes

- Requires installation of platform-specific expert skills
- Natural language support for English and Spanish
- Handles platform-specific API differences automatically
- Optimized for cross-platform reporting and analytics
- BigQuery queries are production-ready

## 🛠️ Architecture

```
skills/unified-ads-data-model/
├── SKILL.md                    # Skill documentation
└── Integration with:
    ├── google-ads-expert/
    ├── linkedin-ads-expert/
    └── microsoft-ads-expert/
```

## 🚀 Usage Examples

### Example 1: Cross-Platform Performance
```
"Generate a unified query to compare performance metrics
(impressions, clicks, conversions, ROAS) across
Google Ads, LinkedIn, and Microsoft for Q4 2025"
```

### Example 2: Platform Comparison
```
"Create a report showing which platform has the highest ROAS
for campaigns in the 'Search' category over the last 90 days"
```

### Example 3: BigQuery Schema
```
"Generate a BigQuery schema for unified ads data with
daily partitioning and platform clustering"
```

### Example 4: Platform Translation
```
"Translate this GAQL query to Microsoft Advertising:
SELECT campaign.name, metrics.impressions, metrics.clicks
FROM campaign
WHERE segments.date LAST_30_DAYS"
```

## 📄 License

Generated with ⚡ by Thor & Paco

## 🤝 Contributions

This skill integrates with Google Ads Expert, LinkedIn Ads Expert, and Microsoft Advertising Expert
to provide seamless cross-platform analytics and reporting.
