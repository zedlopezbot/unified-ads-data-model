# Unified Ads Data Model Skill

## Purpose
Makes Thor an expert on managing a unified data model across Google Ads, LinkedIn Ads, and Microsoft Advertising platforms. Enables unified reporting, cross-platform comparisons, and normalized data schemas.

## When to Use
- User needs to create unified data structures for multiple ad platforms
- Building cross-platform reporting systems
- Normalizing data from different ad platforms
- Creating unified analytics dashboards
- Migrating data between platforms

## Capabilities

### Unified Data Schema
- Creates normalized schemas that work across all three platforms
- Handles platform-specific field mappings
- Provides unified data types
- Maintains platform metadata for traceability

### Data Normalization
- Converts platform-specific formats to unified model
- Handles metric name differences (e.g., "Clicks" vs "clicks")
- Maps entity types (Campaign/Campaign, AdGroup/Ad Group)
- Normalizes date formats and time zones

### Cross-Platform Queries
- Generates unified queries that can be translated to each platform
- Supports GAQL, LinkedIn Query Language, and Microsoft Advertising queries
- Provides platform-specific syntax variations
- Maps common metrics across platforms

### Data Integration
- Google Ads → Unified Model
- LinkedIn Ads → Unified Model
- Microsoft Advertising → Unified Model
- Bidirectional mapping (platform ↔ unified)

### Reporting
- Cross-platform performance comparison
- Unified metrics aggregation
- Platform-specific drill-down capabilities
- Time-series analysis across platforms

## Inputs

### Required
- Natural language description of data need
- Target platforms (one or multiple)

### Optional
- Metric mappings (custom mappings if needed)
- Date range for reports
- Grouping/aggregation preferences

## Platform Support

### Google Ads
- **Entities:** Campaigns, AdGroups, Keywords, Ads, Bids, Budgets
- **Metrics:** Impressions, Clicks, Conversions, Cost, CPC, CTR, CPA, ROAS
- **API Version:** v18

### LinkedIn Ads
- **Entities:** Campaigns, AdGroups, Creatives, Audiences, Targets, Bids
- **Metrics:** Impressions, Clicks, Conversions, Cost, CTR, CPC, CPA, Leads, Engagement rate
- **API Version:** Latest as of 2026

### Microsoft Advertising
- **Entities:** Campaigns, AdGroups, Ads, Keywords, Audiences, Targets, Bids
- **Metrics:** Impressions, Clicks, Conversions, Cost, CTR, CPC, CPA, Conversion rate
- **API Version:** Latest as of 2026

## Unified Data Schema

### Core Entities
```typescript
interface UnifiedCampaign {
  id: string;
  name: string;
  platform: 'google' | 'linkedin' | 'microsoft';
  status: 'ENABLED' | 'PAUSED' | 'REMOVED';
  budget: number;
  budgetCurrency: string;
  startDate: Date;
  endDate: Date;
  metrics: UnifiedMetrics;
}

interface UnifiedMetrics {
  impressions: number;
  clicks: number;
  conversions: number;
  cost: number;
  currency: string;
  dateRange: string;
  cpc: number;
  ctr: number;
  cpa: number;
  roas: number;
}

interface UnifiedReport {
  campaigns: UnifiedCampaign[];
  period: {
    start: Date;
    end: Date;
  };
  aggregations: {
    byPlatform: { [key: string]: UnifiedMetrics };
    byDate: { [key: string]: UnifiedMetrics };
  };
}
```

### Platform Mappings

#### Google Ads → Unified
```typescript
const googleAdsMapping = {
  CampaignName: 'name',
  Impressions: 'impressions',
  Clicks: 'clicks',
  Conversions: 'conversions',
  Cost: 'cost',
  Ctr: 'ctr',
  Cpc: 'cpc',
  Cpa: 'cpa',
  Roas: 'roas',
};
```

#### LinkedIn Ads → Unified
```typescript
const linkedInAdsMapping = {
  Campaign: 'name',
  Impressions: 'impressions',
  Clicks: 'clicks',
  Conversions: 'conversions',
  Cost: 'cost',
  Ctr: 'ctr',
  Cpc: 'cpc',
  Cpa: 'cpa',
};
```

#### Microsoft Advertising → Unified
```typescript
const microsoftAdsMapping = {
  CampaignName: 'name',
  Impressions: 'impressions',
  Clicks: 'clicks',
  Conversions: 'conversions',
  Cost: 'cost',
  Ctr: 'ctr',
  Cpc: 'cpc',
  Cpa: 'cpa',
};
```

## Unified → Platform Translations

### Example Queries

#### Unified Request → Platform-Specific
```
User: "Get campaign performance across all platforms"

Unified Query:
SELECT campaign_id, campaign_name, platform,
       SUM(impressions), SUM(clicks), SUM(conversions), SUM(cost)
FROM unified_campaigns
WHERE date_range = LAST_30_DAYS
GROUP BY platform, campaign_id

→ Google Ads (GAQL):
SELECT CampaignName, Impressions, Clicks, Conversions, Cost
FROM CAMPAIGN_PERFORMANCE_REPORT
DURING LAST_30_DAYS

→ LinkedIn Ads (LinkedIn Query):
SELECT campaign.name, SUM(impressions), SUM(clicks), SUM(conversions), SUM(cost)
FROM campaign_performance
WHERE date_range = LAST_30_DAYS

→ Microsoft Advertising (Microsoft Query):
SELECT CampaignName, Impressions, Clicks, Conversions, Cost
FROM CampaignPerformance
WHERE date_range = LAST_30_DAYS
```

### Unified Metrics Calculation

```typescript
function calculateUnifiedMetrics(platformData: any[], platform: string): UnifiedMetrics {
  const normalized = platformData.map(item => {
    const mapping = platform === 'google' ? googleAdsMapping :
                     platform === 'linkedin' ? linkedInAdsMapping :
                     microsoftAdsMapping;
    
    return {
      impressions: item[mapping.Impressions] || 0,
      clicks: item[mapping.Clicks] || 0,
      conversions: item[mapping.Conversions] || 0,
      cost: item[mapping.Cost] || 0,
    };
  });

  const totals = normalized.reduce((acc, curr) => ({
    impressions: acc.impressions + curr.impressions,
    clicks: acc.clicks + curr.clicks,
    conversions: acc.conversions + curr.conversions,
    cost: acc.cost + curr.cost,
  }), { impressions: 0, clicks: 0, conversions: 0, cost: 0 });

  const cpc = totals.clicks > 0 ? totals.cost / totals.clicks : 0;
  const ctr = totals.impressions > 0 ? (totals.clicks / totals.impressions) * 100 : 0;
  const cpa = totals.conversions > 0 ? totals.cost / totals.conversions : 0;
  const roas = totals.cost > 0 ? totals.cost / totals.cost : 0;

  return {
    ...totals,
    cpc,
    ctr,
    cpa,
    roas,
    dateRange: 'LAST_30_DAYS',
  };
}
```

## Cross-Platform Comparison

### Example: Compare ROAS Across Platforms
```typescript
function compareROASAcrossPlatforms(unifiedData: UnifiedReport[]): ComparisonResult {
  const platforms = ['google', 'linkedin', 'microsoft'];
  
  const roasByPlatform = {};
  for (const platform of platforms) {
    const platformData = unifiedData.filter(d => d.platform === platform);
    const unifiedMetrics = platformData.map(d => d.metrics);
    const roas = calculateUnifiedMetrics(unifiedMetrics).roas;
    roasByPlatform[platform] = roas;
  }

  return {
    winner: Object.entries(roasByPlatform).reduce((a, [k, v]) => v > a[1] ? [k, v] : a, ['', -Infinity]),
    roasByPlatform,
    insights: generateComparisonInsights(roasByPlatform),
  };
}

function generateComparisonInsights(roas: Record<string, number>): string[] {
  const insights = [];
  const maxROAS = Math.max(...Object.values(roas));
  const minROAS = Math.min(...Object.values(roas));

  if (maxROAS > minROAS * 2) {
    insights.push(`Significant ROAS variance detected: ${maxROAS.toFixed(2)}x vs ${minROAS.toFixed(2)}x`);
  }

  const avgROAS = Object.values(roas).reduce((a, b) => a + b, 0) / Object.keys(roas).length;
  for (const [platform, value] of Object.entries(roas)) {
    if (value < avgROAS) {
      insights.push(`${platform.toUpperCase()} ROAS (${value.toFixed(2)}) is below average (${avgROAS.toFixed(2)})`);
    }
  }

  return insights;
}
```

## Data Synchronization

### Platform to Unified
```typescript
async function syncToUnifiedModel(platform: string, apiData: any[]): Promise<UnifiedCampaign[]> {
  const mapping = platform === 'google' ? googleAdsMapping :
                   platform === 'linkedin' ? linkedInAdsMapping :
                   microsoftAdsMapping;

  return apiData.map(item => ({
    id: `${platform}_${item[mapping.id || item.id]}`,
    name: item[mapping.CampaignName || item.name],
    platform: platform as 'google' | 'linkedin' | 'microsoft',
    status: normalizeStatus(item.status),
    budget: item[mapping.Budget] || item.budget,
    budgetCurrency: 'USD',
    startDate: parseDate(item[mapping.StartDate] || item.startDate),
    endDate: parseDate(item[mapping.EndDate] || item.endDate),
    metrics: normalizeMetrics(item),
  }));
}
```

### Unified to Platform
```typescript
function translateToPlatform(unified: UnifiedCampaign[], targetPlatform: string): any[] {
  const reverseMapping = targetPlatform === 'google' ? reverseMap(googleAdsMapping) :
                         targetPlatform === 'linkedin' ? reverseMap(linkedInAdsMapping) :
                         reverseMap(microsoftAdsMapping);

  return unified.map(item => ({
    [reverseMapping.id]: item.id.replace(`${targetPlatform}_`, ''),
    [reverseMapping.CampaignName]: item.name,
    [reverseMapping.status]: denormalizeStatus(item.status),
    [reverseMapping.Budget]: item.budget,
    ...translateMetrics(item.metrics, targetPlatform),
  }));
}
```

## Integration with Existing Skills

This skill integrates with:
- **Google Ads Expert** (`/skills/google-ads-expert/`)
- **LinkedIn Ads Expert** (`/skills/linkedin-ads-expert/`)
- **Microsoft Advertising Expert** (`/skills/microsoft-ads-expert/`)

### Workflow
1. Use platform-specific expert skills to fetch data
2. Normalize data using unified schema
3. Store in unified data model
4. Generate cross-platform reports
5. Enable platform comparisons and insights

## BigQuery Integration

### Unified Schema
```sql
CREATE TABLE IF NOT EXISTS `project.unified_ads_data` (
  unified_id STRING,
  platform STRING,
  campaign_id STRING,
  campaign_name STRING,
  status STRING,
  budget FLOAT64,
  budget_currency STRING,
  start_date DATE,
  end_date DATE,
  impressions INT64,
  clicks INT64,
  conversions INT64,
  cost FLOAT64,
  cpc FLOAT64,
  ctr FLOAT64,
  cpa FLOAT64,
  roas FLOAT64,
  date_range STRING,
  sync_timestamp TIMESTAMP
) PARTITION BY date_range
CLUSTER BY platform
ORDER BY sync_timestamp;
```

### Unified Reports
```sql
-- Cross-platform comparison
SELECT 
  platform,
  SUM(impressions) as total_impressions,
  SUM(clicks) as total_clicks,
  SUM(conversions) as total_conversions,
  SUM(cost) as total_cost,
  AVG(cpa) as avg_cpa,
  AVG(roas) as avg_roas
FROM `project.unified_ads_data`
WHERE date_range = 'LAST_30_DAYS'
GROUP BY platform;

-- Best performing campaigns across platforms
SELECT
  platform,
  campaign_name,
  roas,
  CASE 
    WHEN roas > 3 THEN 'Excellent'
    WHEN roas > 2 THEN 'Good'
    WHEN roas > 1 THEN 'Average'
    ELSE 'Needs Optimization'
  END as performance_rating
FROM `project.unified_ads_data`
WHERE date_range = 'LAST_30_DAYS'
ORDER BY roas DESC
LIMIT 10;
```

## API References
- **Google Ads API**: https://developers.google.com/google-ads/api
- **LinkedIn Ads API**: https://learn.microsoft.com/en-us/linkedin/shared/references/v2/
- **Microsoft Advertising API**: https://learn.microsoft.com/en-us/advertising/
- **BigQuery**: https://cloud.google.com/bigquery/docs

## Notes
- Unified model maintains platform metadata for traceability
- Each platform's expert skill handles API specifics
- This skill focuses on normalization and cross-platform operations
- Requires platform-specific API keys for data fetching
- Supports both English and Spanish natural language inputs
- Designed for analytics dashboards and reporting systems
