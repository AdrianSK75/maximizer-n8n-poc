# Setup Guide - Romanian Lead Scraper & AI Analyzer

This guide walks you through setting up the n8n workflow from scratch.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [n8n Installation](#n8n-installation)
3. [Import Workflow](#import-workflow)
4. [Configure Credentials](#configure-credentials)
5. [Customize Agency Profile](#customize-agency-profile)
6. [Test the Workflow](#test-the-workflow)
7. [Configure Outputs](#configure-outputs)
8. [Production Deployment](#production-deployment)

---

## Prerequisites

### Required

- **n8n instance** (version 1.0.0+)
  - Cloud: [n8n.cloud](https://n8n.cloud) (easiest option)
  - Self-hosted: Docker, npm, or Desktop app
- **Anthropic API key** (Claude AI)
  - Sign up at [console.anthropic.com](https://console.anthropic.com/)
  - Generate API key from Settings > API Keys
  - Recommended: $10-20 credit for testing

### Optional

- **Google account** (for Google Sheets export)
- **SMTP credentials** (for email reports)

---

## n8n Installation

### Option 1: n8n Cloud (Recommended for POC)

1. Go to [n8n.cloud](https://n8n.cloud)
2. Sign up for a free account
3. Create a new workspace
4. You're ready to import the workflow!

### Option 2: Docker (Self-hosted)

```bash
# Pull the n8n image
docker pull n8nio/n8n

# Run n8n
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

Access n8n at: http://localhost:5678

### Option 3: npm (Self-hosted)

```bash
# Install n8n globally
npm install n8n -g

# Start n8n
n8n start
```

Access n8n at: http://localhost:5678

---

## Import Workflow

1. **Open n8n**
   - Go to your n8n instance URL

2. **Import the workflow file**
   - Click on **Workflows** in the left sidebar
   - Click **Import from File** button
   - Select `romanian-lead-scraper-workflow.json`
   - Click **Import**

3. **Verify import**
   - You should see "Romanian Lead Scraper & AI Analyzer" workflow
   - Open it to view all nodes

---

## Configure Credentials

### Anthropic API Key (Required)

1. **Get your API key**
   - Go to [console.anthropic.com](https://console.anthropic.com/)
   - Navigate to Settings > API Keys
   - Click "Create Key"
   - Copy the key (starts with `sk-ant-...`)

2. **Add credential in n8n**
   - In n8n, go to **Settings** (gear icon) > **Credentials**
   - Click **Add Credential**
   - Search for "Header Auth" or "HTTP Header Auth"
   - Fill in:
     - **Credential Name**: `Anthropic API Key`
     - **Header Name**: `x-api-key`
     - **Header Value**: Your API key (paste the key you copied)
   - Click **Save**

3. **Link credential to workflow**
   - Open the workflow
   - Click on the "Call Claude API" node
   - In the "Credential for Header Auth" field, select "Anthropic API Key"
   - Save the node

### Google Sheets (Optional)

Only if you want to export to Google Sheets:

1. **Add Google Sheets credential**
   - Go to Settings > Credentials
   - Click "Add Credential"
   - Search for "Google Sheets API"
   - Click "Sign in with Google"
   - Authorize n8n to access your Google Sheets

2. **Create a Google Sheet**
   - Go to [sheets.google.com](https://sheets.google.com)
   - Create a new spreadsheet
   - Name it: "Romanian Leads Analysis"
   - Copy the Sheet ID from the URL:
     ```
     https://docs.google.com/spreadsheets/d/[SHEET_ID]/edit
     ```

3. **Configure the export node**
   - Open the workflow
   - Find the "Export to Google Sheets" node (currently disabled)
   - Click to enable it
   - Set the Document ID to your Sheet ID
   - Select your Google Sheets credential
   - Save

---

## Customize Agency Profile

The workflow comes with a default agency profile. Customize it to match your agency:

1. **Open the workflow**
   - Click on "Romanian Lead Scraper & AI Analyzer"

2. **Edit the "Build Agency Profile Object" node**
   - Click on this node to open it
   - You'll see JavaScript code with the agency profile

3. **Modify the profile**
   ```javascript
   const agencyProfile = {
     agency_name: "Your Agency Name Here",

     services: [
       "Your Service 1",
       "Your Service 2",
       "Your Service 3"
     ],

     target_industry: "your-industry", // e.g., "e-commerce", "SaaS", "healthcare"

     target_niche: "specific niche description", // e.g., "D2C fashion brands"

     icp: {
       revenue_min: 500000,      // Minimum annual revenue in EUR
       revenue_max: 5000000,     // Maximum annual revenue in EUR
       employees_min: 10,        // Minimum employee count
       employees_max: 100,       // Maximum employee count

       locations: [              // Target cities in Romania
         "București",
         "Cluj-Napoca",
         "Timișoara",
         "Iași",
         "Brașov"
       ],

       caen_codes: [             // Industry codes
         "4791",  // Retail sale via mail order or Internet
         "4799"   // Other retail sale not in stores
       ]
     },

     strategic_positioning: "Your value proposition and positioning statement",

     typical_pain_points: [
       "Pain point 1 your service solves",
       "Pain point 2 your service solves",
       "Pain point 3 your service solves"
     ]
   };
   ```

4. **Save the node**
   - Click "Save" or Ctrl+S

### Understanding CAEN Codes

CAEN codes classify business activities in Romania. Common codes for e-commerce:

- **4791**: Retail sale via mail order houses or via Internet
- **4799**: Other retail sale not in stores, stalls or markets
- **6201**: Computer programming activities
- **7311**: Advertising agencies

Find more codes at: [listafirme.ro/coduri-caen](https://www.listafirme.ro/coduri-caen/)

---

## Test the Workflow

### Run a Test

1. **Execute the workflow**
   - Click the **Execute Workflow** button (play icon)
   - Watch the nodes light up as they execute

2. **Monitor progress**
   - Each node will show a green checkmark when complete
   - The "Split In Batches" node processes leads one by one
   - Total execution time: 2-5 minutes for 20 leads

3. **View results**
   - Click on the "Final Output" node
   - Switch to the **Output** tab
   - You'll see JSON with all analyzed leads

### Understanding the Output

```json
{
  "success": true,
  "timestamp": "2025-01-21T10:30:00.000Z",
  "total_leads": 20,
  "leads": [
    {
      "company_name": "Fashion Boutique SRL",
      "revenue": 850000,
      "employees": 22,
      "location": "București",
      "fit_score": 8,
      "fit_category": "High Fit",
      "match_reasoning": "...",
      "suggested_approach": "...",
      // ... more fields
    }
  ]
}
```

### Troubleshooting Test Issues

**Issue**: Workflow fails on "Call Claude API" node
- **Check**: API key is correctly configured
- **Check**: You have API credits in your Anthropic account
- **Solution**: Go to console.anthropic.com and verify your account status

**Issue**: No output data
- **Check**: All nodes completed successfully (green checkmarks)
- **Solution**: Click on each node to see error messages

**Issue**: "Parse & Merge AI Analysis" fails
- **Check**: Claude's response format in the previous node
- **Solution**: Claude should return valid JSON. Check the API response structure.

---

## Configure Outputs

### Option 1: View in n8n

Default option - no configuration needed. Just view results in the "Final Output" node.

### Option 2: Google Sheets Export

1. Follow the "Google Sheets (Optional)" section in [Configure Credentials](#configure-credentials)
2. Enable the "Export to Google Sheets" node
3. Run the workflow
4. Open your Google Sheet to see results

### Option 3: JSON File Export

Add a "Write Binary File" node:

1. **Add the node**
   - After "Format for Export", add a new node
   - Search for "Write Binary File"

2. **Configure**
   - File Name: `leads-{{ $now.format('yyyy-MM-dd-HHmmss') }}.json`
   - File Content: `{{ JSON.stringify($json) }}`

3. **Save and test**

### Option 4: Email Report

Add a "Send Email" node:

1. **Add Gmail/SMTP credentials**
   - Settings > Credentials > Add Credential
   - Choose "Gmail" or "SMTP"

2. **Add Send Email node**
   - After "Format for Export"
   - Search for "Send Email"

3. **Configure email**
   - To: your@email.com
   - Subject: `Lead Analysis Report - {{ $now.format('yyyy-MM-dd') }}`
   - Email Format: HTML
   - Body: Create HTML table with leads

### Option 5: Webhook Response

For API integration:

1. **Replace Manual Trigger with Webhook**
   - Delete "Manual Trigger" node
   - Add "Webhook" node
   - Set HTTP Method: POST or GET
   - Copy the webhook URL

2. **Add "Respond to Webhook" node at the end**
   - Connect after "Final Output"
   - Response Body: `{{ $json }}`

3. **Test**
   - Call the webhook URL
   - Receive JSON response with analyzed leads

---

## Production Deployment

### Replace Sample Data with Real Scraping

The POC uses sample data. For production:

1. **Install dependencies in n8n**
   - If self-hosted, install cheerio or puppeteer in your n8n environment

2. **Update "Parse Company Data" node**
   - Replace sample data generation with HTML parsing
   - Use the actual HTML from "Fetch listafirme.ro Page"

Example with cheerio:
```javascript
const cheerio = require('cheerio');
const html = $input.item.json.data;
const $ = cheerio.load(html);

const companies = [];

// Parse company listings (adjust selectors based on actual HTML)
$('.company-item').each((i, el) => {
  companies.push({
    company_name: $(el).find('.name').text().trim(),
    revenue: parseFloat($(el).find('.revenue').text().replace(/[^\d]/g, '')),
    employees: parseInt($(el).find('.employees').text()),
    // ... extract other fields
  });
});

return companies.map(c => ({ json: c }));
```

### Add Rate Limiting

1. **In "Split In Batches" node**
   - Add "Options" > "Wait Time Between Batches"
   - Set to 1000ms (1 second) or higher

2. **Add retry logic for Claude API**
   - Use "Error Trigger" node
   - Add "Wait" node before retry

### Implement Caching

1. **Cache scraped data**
   - After "Parse Company Data", add "Write Binary File"
   - Save to: `cache/companies-{{ $now.format('yyyy-MM-dd') }}.json`

2. **Check cache before scraping**
   - Add "Read Binary File" node
   - If cache exists and is recent, skip scraping

### Schedule Automatic Runs

1. **Replace Manual Trigger with Schedule Trigger**
   - Remove "Manual Trigger"
   - Add "Schedule Trigger" node
   - Set frequency: Daily, Weekly, etc.

2. **Configure timing**
   - Run during off-peak hours (e.g., 3 AM)
   - Avoid weekends if the source updates weekdays only

### Monitor & Alerts

1. **Add error handling**
   - Use "Error Trigger" workflow
   - Send email on failure

2. **Track metrics**
   - Log execution time
   - Count successful vs failed analyses
   - Monitor API costs

---

## Cost Estimation

### Anthropic API Costs (Claude Sonnet 3.5)

- **Input**: ~$3 per million tokens
- **Output**: ~$15 per million tokens

For this workflow:
- Per lead: ~1,000 input tokens + 200 output tokens
- Cost per lead: ~$0.006
- Cost for 20 leads: ~$0.12
- Cost for 100 leads: ~$0.60

### n8n Costs

- **Cloud**: Free tier available, then $20/month
- **Self-hosted**: Free (infrastructure costs only)

### Total Monthly Cost (Example)

If running weekly with 50 leads per run:
- 4 runs/month × 50 leads × $0.006 = ~$1.20/month
- n8n Cloud: $20/month (optional)
- **Total**: $1.20 - $21.20/month

---

## Next Steps

1. ✅ Test with sample data
2. ✅ Customize agency profile
3. ✅ Configure output (Google Sheets, email, etc.)
4. ⚠️ Implement real scraping (production)
5. ⚠️ Add caching and rate limiting
6. ⚠️ Schedule automatic runs
7. ⚠️ Monitor and optimize

---

## Support & Resources

- **n8n Community**: [community.n8n.io](https://community.n8n.io)
- **n8n Docs**: [docs.n8n.io](https://docs.n8n.io)
- **Anthropic Docs**: [docs.anthropic.com](https://docs.anthropic.com)
- **Workflow Issues**: Check IMPLEMENTATION_NOTES.md

---

**Ready to analyze leads with AI! 🚀**
