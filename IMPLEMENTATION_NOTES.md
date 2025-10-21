# Implementation Notes - Technical Documentation

This document provides technical details about the workflow implementation, customization options, and production considerations.

## Architecture Overview

### Workflow Design Pattern

The workflow follows a **linear pipeline pattern** with these stages:

1. **Configuration**: Load agency profile and ICP criteria
2. **Data Acquisition**: Scrape/fetch company data
3. **Transformation**: Parse and structure raw data
4. **Enrichment**: AI analysis for each lead
5. **Aggregation**: Collect and sort results
6. **Output**: Export to various destinations

### Data Flow

```
Input: Agency ICP Parameters
  ↓
Fetch: Raw HTML from listafirme.ro
  ↓
Parse: Extract structured company data
  ↓
Batch: Individual leads for AI processing
  ↓
Analyze: Claude AI scoring (1-10)
  ↓
Aggregate: Collect all scored leads
  ↓
Output: JSON, Sheets, Email, etc.
```

---

## Node-by-Node Breakdown

### 1. Manual Trigger / Schedule Trigger

**Purpose**: Initiates the workflow

**Configuration Options**:
- Manual: Click to execute
- Schedule: Cron expression for automation
- Webhook: HTTP endpoint for API integration

**Production Recommendation**: Use Schedule Trigger for automated daily/weekly runs

---

### 2. Set Agency Profile

**Purpose**: Simple key-value storage for agency metadata

**Current Fields**:
- `agency_name` (string)
- `target_industry` (string)
- `target_niche` (string)
- `strategic_positioning` (string)
- `revenue_min` (number)
- `revenue_max` (number)
- `employees_min` (number)
- `employees_max` (number)

**Limitations**: Cannot store arrays or nested objects directly

**Note**: This node is primarily for demonstration. The next node builds the complete object.

---

### 3. Build Agency Profile Object

**Purpose**: Creates the complete agency profile object with nested structures

**Type**: Code (JavaScript)

**Key Sections**:

```javascript
const agencyProfile = {
  agency_name: "Digital Growth Agency",

  // Services offered (used in AI prompt)
  services: ["Facebook Ads", "Google Ads", "Social Media Management"],

  // ICP criteria (for filtering and scoring)
  icp: {
    revenue_min: 500000,
    revenue_max: 5000000,
    employees_min: 10,
    employees_max: 100,
    locations: ["București", "Cluj-Napoca", "Timișoara"],
    caen_codes: ["4791", "4799"]
  },

  // Context for AI analysis
  strategic_positioning: "...",
  typical_pain_points: [...]
};
```

**Customization Points**:

1. **Add new ICP criteria**:
   ```javascript
   icp: {
     // ... existing fields
     min_years_in_business: 2,
     max_years_in_business: 10,
     requires_website: true,
     exclude_caen_codes: ["1234", "5678"]
   }
   ```

2. **Add industry-specific data**:
   ```javascript
   industry_keywords: ["fashion", "apparel", "clothing", "boutique"],
   competitor_names: ["Competitor 1", "Competitor 2"]
   ```

3. **Multiple ICPs**:
   ```javascript
   icps: [
     { segment: "Small", revenue_min: 100000, revenue_max: 500000, ... },
     { segment: "Medium", revenue_min: 500000, revenue_max: 2000000, ... },
     { segment: "Large", revenue_min: 2000000, revenue_max: 10000000, ... }
   ]
   ```

---

### 4. Fetch listafirme.ro Page

**Purpose**: HTTP request to scrape Romanian company data

**Type**: HTTP Request

**Current Configuration**:
- Method: GET
- URL: `https://www.listafirme.ro/caen-4791/`
- Timeout: 30 seconds
- Follow Redirects: Yes (max 5)

**URL Structure for listafirme.ro**:

```
https://www.listafirme.ro/caen-[CODE]/
https://www.listafirme.ro/caen-[CODE]/page/[PAGE_NUMBER]/
https://www.listafirme.ro/[CITY]/
https://www.listafirme.ro/[CITY]/caen-[CODE]/
```

**Examples**:
- E-commerce in București: `https://www.listafirme.ro/bucuresti/caen-4791/`
- Second page: `https://www.listafirme.ro/caen-4791/page/2/`

**Pagination Implementation**:

For production, loop through multiple pages:

```javascript
const baseUrl = "https://www.listafirme.ro/caen-4791/page/";
const maxPages = 5; // Scrape first 5 pages

// In a loop node or code node:
for (let page = 1; page <= maxPages; page++) {
  const url = `${baseUrl}${page}/`;
  // Fetch and parse each page
}
```

**Rate Limiting**:
- Add 2-5 second delays between requests
- Use n8n's "Wait" node or setTimeout in code
- Monitor for HTTP 429 (Too Many Requests)

**Headers to Add**:
```javascript
{
  "User-Agent": "Mozilla/5.0 (compatible; LeadResearchBot/1.0)",
  "Accept": "text/html,application/xhtml+xml",
  "Accept-Language": "ro-RO,ro;q=0.9,en;q=0.8"
}
```

---

### 5. Parse Company Data

**Purpose**: Extract structured data from HTML

**Type**: Code (JavaScript)

**POC Implementation**: Returns hardcoded sample data (20 companies)

**Production Implementation Options**:

#### Option A: Cheerio (Server-side HTML parsing)

```javascript
const cheerio = require('cheerio');
const html = $input.item.json.data;
const $ = cheerio.load(html);

const companies = [];

// Adjust selectors based on actual HTML structure
$('.company-card').each((i, element) => {
  const $el = $(element);

  companies.push({
    company_name: $el.find('.company-name').text().trim(),
    cui: $el.find('.cui').text().replace('CUI:', '').trim(),
    caen_code: $el.find('.caen').text().trim(),
    revenue: parseRevenue($el.find('.revenue').text()),
    employees: parseInt($el.find('.employees').text()) || 0,
    location: $el.find('.location').text().trim(),
    year_established: parseInt($el.find('.year').text()) || null,
    phone: $el.find('.phone').text().trim(),
    website: $el.find('.website a').attr('href') || '',
    address: $el.find('.address').text().trim()
  });
});

function parseRevenue(text) {
  // Handle formats like "850.000 lei" or "€ 850,000"
  const number = text.replace(/[^\d]/g, '');
  return parseInt(number) || 0;
}

return companies.map(c => ({
  json: {
    ...c,
    agency_profile: $input.item.json.agency_profile
  }
}));
```

#### Option B: Puppeteer (JavaScript-rendered pages)

If listafirme.ro uses JavaScript to load content:

```javascript
const puppeteer = require('puppeteer');

const browser = await puppeteer.launch({ headless: true });
const page = await browser.newPage();

await page.goto('https://www.listafirme.ro/caen-4791/', {
  waitUntil: 'networkidle2'
});

// Wait for company cards to load
await page.waitForSelector('.company-card');

// Extract data
const companies = await page.evaluate(() => {
  const cards = document.querySelectorAll('.company-card');
  return Array.from(cards).map(card => ({
    company_name: card.querySelector('.company-name')?.textContent.trim(),
    revenue: card.querySelector('.revenue')?.textContent.trim(),
    // ... extract other fields
  }));
});

await browser.close();

return companies.map(c => ({ json: c }));
```

**Data Validation**:

Add validation to ensure data quality:

```javascript
function validateCompany(company) {
  const errors = [];

  if (!company.company_name) errors.push('Missing company name');
  if (!company.cui || !/^RO\d+$/.test(company.cui)) errors.push('Invalid CUI');
  if (company.revenue < 0) errors.push('Invalid revenue');
  if (company.employees < 0) errors.push('Invalid employee count');

  return {
    isValid: errors.length === 0,
    errors: errors
  };
}

const validCompanies = companies.filter(c => {
  const validation = validateCompany(c);
  if (!validation.isValid) {
    console.log(`Skipping ${c.company_name}: ${validation.errors.join(', ')}`);
  }
  return validation.isValid;
});
```

---

### 6. Split In Batches

**Purpose**: Process leads sequentially through Claude API

**Configuration**:
- Batch Size: 1 (process one lead at a time)
- Options: Can add wait time between batches

**Why Sequential Processing?**:
- Avoids rate limiting from Anthropic API
- Allows monitoring of individual lead analysis
- Easier error handling and debugging

**For Production**:

Increase batch size if you have higher rate limits:

```javascript
// Process 5 leads at a time
batchSize: 5
```

Add delays:
```javascript
options: {
  waitTimeBetweenBatches: 2000 // 2 seconds
}
```

**Batch Processing Strategy**:

For large datasets (100+ leads), consider:

1. **Priority batching**: Process high-potential leads first
2. **Time-based batching**: Split into morning/evening runs
3. **Incremental processing**: Store progress, resume on failure

---

### 7. Call Claude API

**Purpose**: AI-powered lead analysis and scoring

**Type**: HTTP Request

**API Configuration**:
- Endpoint: `https://api.anthropic.com/v1/messages`
- Method: POST
- Model: `claude-3-5-sonnet-20241022`
- Max Tokens: 1024

**Headers**:
```javascript
{
  "x-api-key": "YOUR_API_KEY",
  "anthropic-version": "2023-06-01",
  "content-type": "application/json"
}
```

**Request Body Structure**:

```javascript
{
  "model": "claude-3-5-sonnet-20241022",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "..." // Prompt with agency profile + lead data
    }
  ]
}
```

**Prompt Engineering**:

The prompt is structured in sections:

1. **System Context**: "You are a lead qualification expert..."
2. **Agency Profile**: ICP criteria, services, positioning
3. **Lead Data**: Company details (revenue, employees, etc.)
4. **Task**: Specific output format (JSON schema)
5. **Instructions**: Scoring criteria and reasoning requirements

**Prompt Customization Examples**:

```javascript
// Add industry-specific analysis
"**Additional Context:**
- Analyze their website's e-commerce platform (if available)
- Consider seasonal business patterns in fashion
- Evaluate their social media presence indicators"

// Change scoring criteria
"**Scoring Guidelines:**
- 9-10: Perfect fit - all criteria met, high revenue, great location
- 7-8: Strong fit - most criteria met, minor gaps
- 5-6: Moderate fit - some criteria met, needs qualification
- 3-4: Weak fit - few criteria met, low priority
- 1-2: Poor fit - outside ICP, do not contact"

// Request additional analysis
"Also provide:
- Estimated monthly ad budget capacity: $X,XXX
- Competitor analysis: List 2-3 similar companies they might benchmark against
- Risk factors: Any red flags (declining revenue, very new, etc.)"
```

**Model Selection**:

- **claude-3-5-sonnet-20241022**: Best balance (current choice)
  - Cost: Moderate
  - Quality: High
  - Speed: Fast

- **claude-3-opus-20240229**: Highest quality
  - Cost: High (5x more expensive)
  - Quality: Best
  - Speed: Slower
  - Use when: Maximum accuracy needed

- **claude-3-haiku-20240307**: Fastest, cheapest
  - Cost: Low (15x cheaper)
  - Quality: Good
  - Speed: Very fast
  - Use when: Processing 1000+ leads, simpler scoring

**Error Handling**:

```javascript
// In the HTTP Request node, add error handling:
{
  "continueOnFail": true,
  "options": {
    "timeout": 30000,
    "retry": {
      "maxRetries": 3,
      "retryInterval": 2000
    }
  }
}
```

**Rate Limiting**:

Anthropic API limits (as of 2024):
- Free tier: 50 requests/minute
- Paid tier: 200+ requests/minute

Monitor usage:
```javascript
// Add to workflow
const apiCalls = $input.all().length;
const estimatedTime = (apiCalls * 2) / 60; // in minutes
console.log(`Estimated processing time: ${estimatedTime} minutes`);
```

---

### 8. Parse & Merge AI Analysis

**Purpose**: Extract Claude's JSON response and combine with lead data

**Type**: Code (JavaScript)

**Key Operations**:

1. **Extract Claude's response**:
```javascript
const claudeResponse = $input.item.json.data || {};
const responseText = claudeResponse.content?.[0]?.text || '{}';
```

2. **Parse JSON**:
```javascript
try {
  analysis = JSON.parse(responseText);
} catch (error) {
  // Handle parsing errors
  analysis = { fit_score: 0, fit_category: "Error", ... };
}
```

3. **Merge data**:
```javascript
const enrichedLead = {
  // Original fields
  ...originalLeadData,

  // AI analysis fields
  fit_score: analysis.fit_score,
  fit_category: analysis.fit_category,
  // ...

  // Metadata
  analyzed_at: new Date().toISOString(),
  ai_model: "claude-3-5-sonnet-20241022"
};
```

**Error Handling**:

```javascript
// Validate AI response
function validateAIResponse(analysis) {
  if (!analysis.fit_score || analysis.fit_score < 1 || analysis.fit_score > 10) {
    return { valid: false, error: "Invalid fit_score" };
  }
  if (!analysis.fit_category) {
    return { valid: false, error: "Missing fit_category" };
  }
  return { valid: true };
}

const validation = validateAIResponse(analysis);
if (!validation.valid) {
  console.error(`AI response validation failed: ${validation.error}`);
  // Log for manual review
}
```

**Response Normalization**:

Sometimes Claude returns slightly different formats:

```javascript
// Normalize fit_category
const fitCategoryMap = {
  "high fit": "High Fit",
  "high": "High Fit",
  "medium fit": "Medium Fit",
  "medium": "Medium Fit",
  "low fit": "Low Fit",
  "low": "Low Fit"
};

analysis.fit_category = fitCategoryMap[analysis.fit_category.toLowerCase()]
  || analysis.fit_category;
```

---

### 9. Sort by Fit Score

**Purpose**: Rank leads by AI-determined fit

**Type**: Sort

**Configuration**:
- Sort Field: `fit_score`
- Order: Descending (highest first)

**Multi-level Sorting**:

For production, you might want:

```javascript
// Primary: fit_score (desc)
// Secondary: revenue (desc)
// Tertiary: employees (desc)

sortFields: [
  { fieldName: "fit_score", order: "descending" },
  { fieldName: "revenue", order: "descending" },
  { fieldName: "employees", order: "descending" }
]
```

---

### 10. Filter High Quality Leads

**Purpose**: Keep only leads worth pursuing

**Type**: Filter

**Current Logic**: `fit_score >= 6`

**Advanced Filtering**:

```javascript
// Multiple conditions
conditions: {
  number: [
    { value1: "={{ $json.fit_score }}", operation: "largerEqual", value2: 6 },
    { value1: "={{ $json.revenue }}", operation: "largerEqual", value2: 300000 }
  ],
  string: [
    { value1: "={{ $json.location }}", operation: "contains", value2: "București" }
  ]
}

// Combine with OR logic
combineOperation: "any" // instead of "all"
```

**Dynamic Filtering**:

Filter based on agency profile:

```javascript
// In a Code node instead of Filter node:
const minScore = $input.item.json.agency_profile.min_acceptable_score || 6;
const requiredLocations = $input.item.json.agency_profile.icp.locations;

const qualifiedLeads = $input.all().filter(item => {
  const lead = item.json;
  return lead.fit_score >= minScore &&
         requiredLocations.includes(lead.location);
});

return qualifiedLeads;
```

---

### 11-14. Output Nodes

**Purpose**: Export, format, and deliver results

**Options**:

1. **Generate Report Summary**: Statistics and metadata
2. **Format for Export**: Structure for spreadsheets
3. **Export to Google Sheets**: Direct integration
4. **Final Output**: JSON response

See SETUP_GUIDE.md for detailed configuration of each output type.

---

## Advanced Customizations

### Multi-Source Scraping

Combine data from multiple sources:

```javascript
// Fetch from listafirme.ro
const listaFirmeData = await fetchListaFirme();

// Fetch from Romanian business registry
const registryData = await fetchRegistryData(company.cui);

// Merge data
const enrichedCompany = {
  ...listaFirmeData,
  financial_details: registryData.financial,
  ownership: registryData.owners
};
```

### Parallel AI Processing

For high-volume use cases:

```javascript
// Instead of Split In Batches with size=1
// Use Promise.all() in a Code node

const analysisPromises = companies.map(async company => {
  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: { /* ... */ },
    body: JSON.stringify({ /* ... */ })
  });
  return await response.json();
});

const results = await Promise.all(analysisPromises);
```

**Warning**: Watch for rate limits!

### Lead Scoring Models

Implement multiple scoring models:

```javascript
// Basic fit score (from Claude)
const basicScore = analysis.fit_score;

// Weighted score based on custom criteria
const revenueScore = calculateRevenueScore(lead.revenue, icp);
const locationScore = icp.locations.includes(lead.location) ? 10 : 5;
const maturityScore = calculateMaturityScore(lead.year_established);

const weightedScore = (
  basicScore * 0.5 +
  revenueScore * 0.25 +
  locationScore * 0.15 +
  maturityScore * 0.10
);

lead.weighted_score = weightedScore;
lead.scoring_breakdown = {
  ai_fit: basicScore,
  revenue_fit: revenueScore,
  location_fit: locationScore,
  maturity_fit: maturityScore
};
```

### Lead Deduplication

Prevent analyzing the same company twice:

```javascript
// Store processed CUIs in n8n static data or external DB
const processedCUIs = new Set($workflow.staticData.processed_cuis || []);

const newCompanies = allCompanies.filter(c => !processedCUIs.has(c.cui));

// After processing, update static data
newCompanies.forEach(c => processedCUIs.add(c.cui));
$workflow.staticData.processed_cuis = Array.from(processedCUIs);
```

### Integration with CRM

Export qualified leads directly to your CRM:

```javascript
// HubSpot example
const hubspotAPI = 'https://api.hubapi.com/crm/v3/objects/contacts';

for (const lead of qualifiedLeads) {
  await fetch(hubspotAPI, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${hubspotAPIKey}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      properties: {
        company: lead.company_name,
        phone: lead.phone,
        website: lead.website,
        revenue: lead.revenue,
        fit_score: lead.fit_score,
        // Custom property
        icp_match_reasoning: lead.match_reasoning
      }
    })
  });
}
```

---

## Performance Optimization

### Caching Strategy

```javascript
// Cache scraped data for 24 hours
const cacheKey = `listafirme-${caenCode}-${location}-${date}`;
const cachedData = await getFromCache(cacheKey);

if (cachedData && isFresh(cachedData, 24)) {
  return cachedData;
} else {
  const freshData = await scrapeListaFirme();
  await saveToCache(cacheKey, freshData);
  return freshData;
}
```

### Batch Size Tuning

Test different batch sizes to find optimal throughput:

| Batch Size | Pros | Cons |
|------------|------|------|
| 1 | Easy to debug, safe | Slowest |
| 5 | Good balance | Some risk of rate limits |
| 10+ | Fast | High risk of rate limits, harder to debug |

### Execution Time Estimates

| Leads | Batch Size 1 | Batch Size 5 | Parallel (no limit) |
|-------|-------------|--------------|---------------------|
| 20 | 3-5 min | 1-2 min | 30 sec |
| 50 | 8-12 min | 3-5 min | 1-2 min |
| 100 | 15-20 min | 6-10 min | 2-4 min |
| 500 | 75-100 min | 30-50 min | 10-20 min |

*Assumes 2-3 seconds per Claude API call*

---

## Security Considerations

### API Key Management

- Store API keys in n8n credentials (encrypted)
- Use environment variables for self-hosted setups
- Rotate keys regularly
- Monitor API usage for anomalies

### Data Privacy (GDPR)

- Company data from listafirme.ro is public business information
- Be cautious with personal data (if any)
- Implement data retention policies
- Allow opt-out mechanisms if contacting companies

### Rate Limiting & Respect

- Don't overwhelm listafirme.ro with requests
- Add delays between scraping requests
- Respect robots.txt
- Use descriptive User-Agent
- Consider subscribing to their paid API (if available)

---

## Monitoring & Debugging

### Logging Strategy

Add logging at key points:

```javascript
// At start of workflow
console.log(`[START] Workflow started at ${new Date().toISOString()}`);

// After scraping
console.log(`[SCRAPE] Fetched ${companies.length} companies`);

// After AI analysis
console.log(`[AI] Analyzed ${lead.company_name}: Score ${lead.fit_score}`);

// At end
console.log(`[END] Workflow completed. Processed ${totalLeads} leads in ${executionTime}ms`);
```

### Error Tracking

```javascript
// Collect errors
const errors = [];

try {
  // ... processing
} catch (error) {
  errors.push({
    node: 'Parse Company Data',
    company: company.company_name,
    error: error.message,
    timestamp: new Date().toISOString()
  });
}

// At end of workflow, send error report
if (errors.length > 0) {
  await sendEmail({
    subject: `Workflow Errors: ${errors.length} failures`,
    body: JSON.stringify(errors, null, 2)
  });
}
```

### Execution History

n8n stores execution history. Monitor:
- Success rate
- Average execution time
- Error patterns
- API costs

---

## Production Checklist

Before deploying to production:

- [ ] Replace sample data with real scraping
- [ ] Implement HTML parsing (cheerio/puppeteer)
- [ ] Add rate limiting (delays between requests)
- [ ] Set up error handling and retries
- [ ] Configure caching mechanism
- [ ] Implement deduplication
- [ ] Set up monitoring and alerts
- [ ] Test with small dataset first
- [ ] Verify API costs align with budget
- [ ] Configure output destination (Sheets, CRM, etc.)
- [ ] Schedule workflow runs (if automated)
- [ ] Document customizations for team
- [ ] Set up backup/recovery process
- [ ] Ensure GDPR compliance
- [ ] Test error scenarios (API down, bad HTML, etc.)
- [ ] Optimize batch sizes for throughput

---

## Troubleshooting Common Issues

### Issue: Claude returns malformed JSON

**Symptoms**: Parse error in "Parse & Merge AI Analysis" node

**Solutions**:
1. Add more explicit instructions in prompt: "Return ONLY valid JSON, no additional text"
2. Use regex to extract JSON from response: `responseText.match(/\{[\s\S]*\}/)[0]`
3. Increase max_tokens if response is being cut off

### Issue: Scraping returns empty data

**Symptoms**: No companies found after parsing

**Solutions**:
1. Check if listafirme.ro changed their HTML structure
2. Verify selectors in cheerio/puppeteer code
3. Check for anti-bot measures (captcha, etc.)
4. Add User-Agent header
5. Test URL directly in browser

### Issue: Rate limit exceeded (Anthropic)

**Symptoms**: 429 HTTP error from Claude API

**Solutions**:
1. Reduce batch size to 1
2. Increase delay between batches (2-5 seconds)
3. Upgrade Anthropic plan for higher limits
4. Implement exponential backoff retry logic

### Issue: Workflow times out

**Symptoms**: Execution fails after 5-10 minutes

**Solutions**:
1. Increase n8n execution timeout (Settings > Workflows)
2. Split into smaller batches
3. Use webhook instead of manual trigger
4. Process leads in parallel (with caution)

### Issue: Google Sheets export fails

**Symptoms**: Error on "Export to Google Sheets" node

**Solutions**:
1. Verify Google Sheets credentials are active
2. Check Sheet ID is correct
3. Ensure sheet has correct permissions
4. Try creating a new sheet
5. Check data format matches expected schema

---

## Future Enhancements

Potential improvements for v2:

1. **Machine Learning**:
   - Train custom model on validated leads
   - Improve scoring accuracy over time
   - Predict best outreach timing

2. **Multi-Channel Enrichment**:
   - Fetch social media profiles
   - Check company website with Puppeteer
   - Analyze online reviews
   - Find company news mentions

3. **Automated Outreach**:
   - Generate personalized email templates
   - Send automated LinkedIn messages
   - Schedule follow-ups

4. **Dashboard**:
   - Build real-time analytics dashboard
   - Track conversion rates (lead → customer)
   - Monitor ROI per lead source

5. **A/B Testing**:
   - Test different AI prompts
   - Compare scoring models
   - Optimize conversion rates

---

**For questions or issues, refer to README.md and SETUP_GUIDE.md**
