# Romanian Lead Scraper & AI Analyzer - n8n POC

A Proof of Concept n8n workflow that scrapes Romanian company data from listafirme.ro, analyzes leads using Claude AI to match them against your agency's Ideal Customer Profile (ICP), and outputs scored leads with detailed reasoning.

**NEW:** Now includes **ReAct (Reasoning + Acting)** agentic pattern implementation for autonomous lead research and qualification!

## 🎯 What This Workflow Does

1. **Scrapes Romanian company data** from listafirme.ro (e-commerce companies with CAEN code 4791)
2. **Analyzes each lead using Claude AI** to determine ICP fit based on:
   - Revenue range
   - Employee count
   - Location
   - Industry/CAEN code
   - Company maturity
3. **Scores and ranks leads** with detailed reasoning and suggested approach
4. **Exports results** to Google Sheets, JSON, or other formats

## 🤖 Two Workflow Options

This repository includes **two workflow implementations**:

### 1. Simple Pipeline (`romanian-lead-scraper-workflow.json`)
**Best for:** High-volume processing, budget constraints, quick results

- **Pattern:** Linear pipeline
- **Claude API calls:** 1 per lead
- **Cost:** ~$0.013 per lead
- **Speed:** Fast (~2-5 min for 20 leads)
- **Data sources:** Basic company data only
- **Use case:** When you need to quickly qualify many leads with basic information

### 2. ReAct Agent (`romanian-lead-scraper-react-agent.json`) ⭐ NEW
**Best for:** High-quality leads, in-depth research, maximum accuracy

- **Pattern:** ReAct (Reasoning + Acting) - Agentic approach
- **Claude API calls:** 1-5 per lead (avg ~3)
- **Cost:** ~$0.04 per lead (3x more expensive)
- **Speed:** Slower (iterations for research)
- **Data sources:** Autonomous multi-source enrichment
  - Website analysis
  - Social media presence
  - News mentions
  - And more...
- **Use case:** When lead quality is critical and you need deep insights

**Key Difference:** The ReAct agent autonomously decides what additional information to gather about each lead, iteratively researching and reasoning until confident in its qualification.

**Read the full guide:** See `REACT_PATTERN_GUIDE.md` for detailed documentation on the ReAct implementation.

## 🚀 Quick Start

### Prerequisites

- n8n instance (cloud or self-hosted)
- Anthropic API key (for Claude AI)
- Optional: Google Sheets account (for output)

### Installation

1. **Import the workflow into n8n:**
   - Open your n8n instance
   - Go to Workflows > Import from File
   - Select `romanian-lead-scraper-workflow.json`
   - Click Import

2. **Configure Anthropic API credentials:**
   - Go to Settings > Credentials
   - Add new credential: "Header Auth"
   - Name it: "Anthropic API Key"
   - Add header:
     - Name: `x-api-key`
     - Value: `your-anthropic-api-key`
   - Save

3. **Configure agency profile:**
   - Open the "Build Agency Profile Object" node
   - Modify the `agencyProfile` object with your agency's data:
     ```javascript
     const agencyProfile = {
       agency_name: "Your Agency Name",
       services: ["Your Services"],
       target_industry: "your industry",
       target_niche: "your niche",
       icp: {
         revenue_min: 500000,
         revenue_max: 5000000,
         employees_min: 10,
         employees_max: 100,
         locations: ["București", "Cluj-Napoca"],
         caen_codes: ["4791", "4799"]
       },
       // ... customize other fields
     };
     ```

4. **Optional: Configure Google Sheets output:**
   - Create a Google Sheet
   - Enable the "Export to Google Sheets" node (currently disabled)
   - Add Google Sheets credentials in n8n
   - Update the `documentId` in the node with your Sheet ID

5. **Run the workflow:**
   - Click "Execute Workflow"
   - Wait for processing (typically 2-5 minutes for 20 leads)
   - View results in the "Final Output" node

## 📊 Output Format

The workflow produces detailed lead analysis:

```json
{
  "company_name": "Fashion Boutique SRL",
  "revenue": 850000,
  "employees": 22,
  "location": "București",
  "fit_score": 8,
  "fit_category": "High Fit",
  "match_reasoning": "Revenue in sweet spot, perfect team size for scaling",
  "key_signals": ["Revenue in target range", "Location match", "E-commerce"],
  "suggested_approach": "Lead with case studies showing ROAS improvements",
  "potential_pain_points": ["Scaling ad spend", "High CAC"]
}
```

## 🏗️ Workflow Architecture

```
Manual Trigger
    ↓
Set Agency Profile
    ↓
Build Agency Profile Object
    ↓
Fetch listafirme.ro Page
    ↓
Parse Company Data (POC: Sample Data)
    ↓
Split In Batches (1 at a time)
    ↓
Call Claude API
    ↓
Parse & Merge AI Analysis
    ↓
Sort by Fit Score (DESC)
    ↓
Filter High Quality Leads (score >= 6)
    ↓
Generate Report Summary
    ↓
Format for Export
    ↓
Final Output / Google Sheets
```

## 🔧 Customization

### Modify ICP Criteria

Edit the `Build Agency Profile Object` node to change:
- Revenue range
- Employee count
- Target locations
- CAEN codes (industry)
- Services offered
- Pain points

### Change Scraping Source

Edit the `Parse Company Data` node:
- **POC Mode**: Currently returns 20 sample companies
- **Production Mode**: Add HTML parsing logic using cheerio or Puppeteer

### Adjust AI Analysis Prompt

Edit the `Call Claude API` node to:
- Change scoring criteria
- Add additional analysis dimensions
- Modify output format
- Request different insights

### Add Output Destinations

The workflow supports multiple outputs:
- Google Sheets (configure the disabled node)
- JSON file (use Write Binary File node)
- Webhook response (use Respond to Webhook)
- Email report (use Send Email node)

## 📈 Expected Results

With the default configuration:
- **Processes**: 20 Romanian e-commerce companies
- **Processing time**: ~2-5 minutes (depends on API rate limits)
- **High-fit leads**: Typically 3-5 companies (score >= 8)
- **Medium-fit leads**: Typically 5-8 companies (score 6-7)
- **API cost**: ~$0.10-0.20 per run (Claude Sonnet pricing)

## ⚠️ Important Notes

### POC Limitations

This is a **Proof of Concept**. For production use:

1. **Scraping**: Replace sample data with actual HTML parsing
   - Add cheerio/puppeteer for dynamic content
   - Handle pagination
   - Add rate limiting and delays
   - Implement error handling

2. **Data Validation**: Add validation for:
   - Missing fields
   - Invalid revenue/employee data
   - Duplicate companies

3. **Rate Limiting**:
   - Add delays between Claude API calls
   - Implement retry logic
   - Monitor API quota

4. **Caching**:
   - Cache scraped data
   - Avoid re-scraping the same companies
   - Store results in database

### Legal & Ethical Considerations

- **Respect robots.txt**: Check listafirme.ro's scraping policy
- **Rate limiting**: Don't overwhelm the source website
- **Data privacy**: Handle company data according to GDPR
- **Terms of service**: Ensure compliance with listafirme.ro ToS

## 🛠️ Troubleshooting

### Claude API errors

**Issue**: "Authentication failed"
- **Solution**: Check your Anthropic API key in credentials

**Issue**: "Rate limit exceeded"
- **Solution**: Add delays in the Split In Batches node

### Scraping issues

**Issue**: "No HTML data received"
- **Solution**: The POC uses sample data. For real scraping, implement HTML parsing

### Google Sheets export not working

**Issue**: Export node is disabled
- **Solution**: Enable the node and configure credentials

## 📚 Additional Resources

### Documentation in this Repository
- **REACT_PATTERN_GUIDE.md** - Complete guide to the ReAct agentic pattern implementation
- **SETUP_GUIDE.md** - Detailed setup instructions for both workflows
- **IMPLEMENTATION_NOTES.md** - Technical implementation details
- **example-output.json** - Example output from simple pipeline workflow
- **example-output-react.json** - Example output from ReAct agent workflow

### External Resources
- [n8n Documentation](https://docs.n8n.io/)
- [Anthropic API Documentation](https://docs.anthropic.com/)
- [listafirme.ro](https://www.listafirme.ro/)
- [CAEN Code Reference](https://www.listafirme.ro/coduri-caen/)
- [ReAct Paper](https://arxiv.org/abs/2210.03629) - Original research paper on ReAct pattern

## 🤝 Support

For issues or questions:
1. Check the **REACT_PATTERN_GUIDE.md** for ReAct agent documentation
2. Check the **SETUP_GUIDE.md** for detailed configuration
3. Review **IMPLEMENTATION_NOTES.md** for technical details
4. Compare **example-output.json** vs **example-output-react.json** to understand the differences
5. Test with the sample data first before modifying

## 📝 License

This is a Proof of Concept for demonstration purposes.

---

**Built with n8n + Claude AI**
