# ReAct Pattern Implementation Guide

## Overview

This document explains the **ReAct (Reasoning + Acting)** agentic pattern implementation in the Romanian Lead Scraper workflow.

## What is ReAct?

ReAct is an agentic pattern that combines **reasoning** (thinking about what to do) with **acting** (taking actions via tools). The agent iteratively:

1. **Thinks** - Reasons about what information is needed
2. **Acts** - Calls a tool to gather information
3. **Observes** - Processes the tool's result
4. **Repeats** - Continues until confident in the answer

## Why ReAct for Lead Qualification?

Traditional approach (original workflow):
- Single API call to Claude with basic company data
- Limited context = potentially inaccurate scoring
- No ability to gather additional information

ReAct approach (new workflow):
- Agent autonomously decides what information to gather
- Iteratively enriches lead data before scoring
- More confident, accurate qualifications
- Transparent reasoning process

## Architecture

### Workflow Structure

```
Manual Trigger
    ↓
Set Agency Profile
    ↓
Fetch Companies (listafirme.ro)
    ↓
Parse Companies (3 sample companies for POC)
    ↓
Process Each Company ──┐
    ↓                  │
Initialize ReAct Session  (Loop for each company)
    ↓                  │
┌───────────────────────┘
│
│ ReAct Loop (max 5 iterations per company)
│ ┌──────────────────────────────────┐
│ │                                  │
└─→ Check Loop Continue              │
    ↓                                 │
    Continue or Exit? ────────────────┤
    ↓ (continue)              ↓ (exit)
    Claude Reasoning Step     Format Final Analysis
    ↓                                 │
    Parse ReAct Response              │
    ↓                                 │
    Route to Tool                     │
    ↓ ↓ ↓ ↓                          │
    Tool Execution:                   │
    - Check Website                   │
    - Search Social Media             │
    - Search News                     │
    - Final Score (exits loop)        │
    ↓ ↓ ↓ ↓                          │
    Merge Tool Results                │
    │                                 │
    └─────────────────────────────────┘
                ↓
    Sort by Fit Score
                ↓
    Generate Final Report
```

### Key Components

#### 1. Initialize ReAct Session

**Purpose:** Sets up the agent's environment with:
- System prompt explaining ReAct methodology
- Agency ICP criteria
- Available tools and their descriptions
- Company data to analyze

**Output:**
```javascript
{
  company: {...},
  agency_profile: {...},
  conversation_history: [
    {role: "system", content: "You are an expert lead qualification agent..."},
    {role: "user", content: "Qualify this company: ..."}
  ],
  iteration: 0,
  max_iterations: 5,
  completed: false,
  tools: [...],
  research_data: {}
}
```

#### 2. ReAct Loop Control

**Check Loop Continue:** Determines if the loop should continue based on:
- `completed` flag (agent called `final_score`)
- `iteration < max_iterations` (prevent infinite loops)

**Continue or Exit:** Routes flow based on loop decision:
- **Continue:** → Claude Reasoning Step
- **Exit:** → Format Final Analysis

#### 3. Claude Reasoning Step

**Purpose:** Agent decides next action using ReAct reasoning

**Request to Claude:**
```json
{
  "model": "claude-3-5-sonnet-20241022",
  "max_tokens": 2048,
  "system": "You are an expert lead qualification agent...",
  "messages": [
    {
      "role": "user",
      "content": "Qualify this company: [data]"
    },
    {
      "role": "assistant",
      "content": "{\"thought\": \"...\", \"action\": \"check_website\", \"action_input\": {...}}"
    },
    {
      "role": "user",
      "content": "Observation: Website has Facebook Pixel..."
    },
    // ... continues
  ]
}
```

**Expected Response:**
```json
{
  "thought": "I have basic company data showing revenue of €850k and 22 employees, which fits the ICP range. However, I need to verify their digital presence and current advertising efforts to properly assess fit. Let me check their website first.",
  "action": "check_website",
  "action_input": {
    "website_url": "www.fashionboutique.ro"
  }
}
```

#### 4. Tool Routing

**Route to Tool** (Switch node): Routes to appropriate tool based on `current_action`:
- `check_website` → Tool: Check Website
- `search_social_media` → Tool: Search Social Media
- `search_news` → Tool: Search News
- `final_score` → Tool: Final Score (exits loop)

#### 5. Tool Implementations

##### Tool: Check Website

**Purpose:** Analyzes company website to assess:
- Digital presence quality
- E-commerce capabilities
- Advertising infrastructure (pixels, analytics)
- Professional appearance

**POC Implementation:** Simulates website analysis with realistic data

**Production Implementation:** Would use:
- Puppeteer for browser automation
- HTML parsing
- Technology detection
- Screenshot capture

**Example Output:**
```javascript
{
  url: "www.fashionboutique.ro",
  accessible: true,
  page_title: "Fashion Boutique SRL - Fashion & Lifestyle E-commerce",
  key_features: [
    "E-commerce platform with product catalog",
    "Online payment integration"
  ],
  technologies_detected: [
    "Facebook Pixel detected",
    "Google Analytics present"
  ],
  advertising_evidence: "Facebook Pixel detected - likely running paid ads"
}
```

##### Tool: Search Social Media

**Purpose:** Finds and analyzes social media presence:
- Platform presence (Facebook, Instagram, LinkedIn)
- Follower counts
- Engagement rates
- Posting frequency
- Ad activity

**POC Implementation:** Simulates social media search

**Production Implementation:** Would use:
- Facebook Graph API
- Instagram API
- LinkedIn API
- Web scraping as fallback

**Example Output:**
```javascript
{
  platforms_found: [
    {
      platform: "Facebook",
      followers: 15000,
      engagement_rate: "2.5%",
      posting_frequency: "3-4 times per week",
      advertising_visible: "Running Facebook ads"
    },
    {
      platform: "Instagram",
      followers: 12000,
      engagement_rate: "4.2%",
      posting_frequency: "Daily"
    }
  ]
}
```

##### Tool: Search News

**Purpose:** Searches for recent news mentions:
- Press releases
- Industry articles
- Growth announcements
- Funding news
- Overall visibility

**POC Implementation:** Simulates news search

**Production Implementation:** Would use:
- Google News API
- Bing News API
- NewsAPI.org
- Custom web scraping

**Example Output:**
```javascript
{
  articles_found: 2,
  recent_mentions: [
    {
      title: "Fashion Boutique SRL expands product line",
      source: "Romanian Business News",
      date: "2025-01-15",
      summary: "Fashion retailer announces expansion..."
    }
  ],
  overall_sentiment: "Positive",
  visibility: "Moderate media presence"
}
```

##### Tool: Final Score

**Purpose:** Provides final lead qualification and exits the loop

**This is the ONLY tool that sets `completed: true`**

**Required Parameters:**
```javascript
{
  fit_score: 1-10,
  fit_category: "High Fit" | "Medium Fit" | "Low Fit",
  match_reasoning: "Detailed explanation",
  key_signals: ["signal1", "signal2"],
  suggested_approach: "How to approach this lead",
  potential_pain_points: ["pain1", "pain2"],
  research_summary: "Summary of all research conducted"
}
```

#### 6. Merge Tool Results

**Purpose:** Consolidates all tool outputs back into the session object

All tools update the session object with:
- Updated `conversation_history` with observation
- Updated `research_data` with gathered information
- Flow continues back to "Check Loop Continue"

#### 7. Format Final Analysis

**Purpose:** Extracts final analysis from completed session

**Handles two scenarios:**

1. **Normal Completion** (agent called `final_score`):
   - Extracts all analysis fields
   - Includes metadata about research process
   - Marks `completed_normally: true`

2. **Forced Exit** (max iterations reached):
   - Creates default analysis
   - Marks for manual review
   - Includes warning about incomplete research

## Example ReAct Flow

Here's a real example of how the agent processes a lead:

### Company: Fashion Boutique SRL
- Revenue: €850,000
- Employees: 22
- Location: București

### Iteration 1

**Thought:** "Basic data shows revenue and employee count within ICP range. Location matches (București). However, I need to verify their digital presence and advertising infrastructure before scoring."

**Action:** `check_website`

**Action Input:** `{ "website_url": "www.fashionboutique.ro" }`

**Observation:**
```
Website Analysis Results:
- URL: www.fashionboutique.ro
- Status: Accessible
- Description: Online fashion store offering trendy clothing
- Tech Stack: Facebook Pixel detected; Google Analytics present
- Advertising: Facebook Pixel detected - likely running paid ads
- Assessment: Professional e-commerce site with digital marketing infrastructure
```

### Iteration 2

**Thought:** "Great! Website confirms they're a legitimate e-commerce operation with advertising infrastructure (Facebook Pixel). Now I need to assess their social media presence to understand their current marketing efforts and audience size."

**Action:** `search_social_media`

**Action Input:** `{ "company_name": "Fashion Boutique SRL" }`

**Observation:**
```
Social Media Search Results:
- Company: Fashion Boutique SRL
- Platforms: Facebook, Instagram
- Facebook: 15,234 followers, 2.5% engagement, posting 3-4x/week
- Instagram: 12,487 followers, 4.2% engagement, posting daily
- Activity: Active social media presence with regular posting
- Ads: Running Facebook and Instagram ads
```

### Iteration 3

**Thought:** "Excellent social presence with good follower counts and engagement. They're already running ads, which means they understand paid marketing. This is a strong fit. I have enough information to provide a confident score."

**Action:** `final_score`

**Action Input:**
```json
{
  "fit_score": 8,
  "fit_category": "High Fit",
  "match_reasoning": "Fashion Boutique SRL is an excellent fit for the agency. Revenue (€850k) and team size (22 employees) are within ICP range. They're in the target location (București), target industry (fashion e-commerce), and already running paid ads with established infrastructure (Facebook Pixel, active social media).",
  "key_signals": [
    "Revenue €850k - within ideal range",
    "22 employees - perfect size",
    "București location - target market",
    "Active Facebook Pixel - understands digital advertising",
    "15k+ Facebook followers - established audience",
    "Already running FB/IG ads - qualified buyer",
    "High Instagram engagement (4.2%) - strong brand presence"
  ],
  "suggested_approach": "Approach with ROAS optimization case studies for fashion e-commerce. Lead with Facebook Ads scaling strategies and social media management to leverage their existing 27k+ follower base. Emphasize data-driven approach to improve their current ad performance.",
  "potential_pain_points": [
    "May be struggling to scale ad spend profitably",
    "Likely has decent ROAS but hitting growth ceiling",
    "Managing ads in-house - may lack advanced optimization",
    "Social engagement is good but could be better optimized"
  ],
  "research_summary": "Conducted 3 iterations: checked website (confirmed e-commerce + FB Pixel), searched social media (found strong presence with 27k+ followers), and completed analysis. High confidence in scoring based on strong ICP match and clear digital marketing maturity."
}
```

**Result:** Loop exits, analysis complete in **3 iterations**

## Output Format

### Final Report Structure

```json
{
  "success": true,
  "summary": {
    "generated_at": "2025-10-22T...",
    "total_leads_analyzed": 3,
    "average_fit_score": 7.3,
    "high_fit_count": 2,
    "medium_fit_count": 1,
    "low_fit_count": 0,
    "react_stats": {
      "total_iterations": 9,
      "avg_iterations_per_lead": 3.0,
      "actions_used": {
        "check_website": 3,
        "search_social_media": 3,
        "search_news": 1,
        "final_score": 3
      }
    },
    "pattern": "ReAct (Reasoning + Acting)",
    "ai_model": "claude-3-5-sonnet-20241022"
  },
  "leads": [
    {
      "company_name": "Fashion Boutique SRL",
      "fit_score": 8,
      "fit_category": "High Fit",
      "match_reasoning": "...",
      "key_signals": [...],
      "research_summary": "...",
      "iterations_used": 3,
      "research_actions_taken": ["check_website", "search_social_media", "final_score"],
      "completed_normally": true,
      "pattern": "ReAct (Reasoning + Acting)"
    }
    // ... more leads
  ],
  "metadata": {
    "workflow": "Romanian Lead Scraper - ReAct Agent",
    "source": "listafirme.ro",
    "target_industry": "e-commerce - fashion and lifestyle"
  }
}
```

## Key Differences from Original Workflow

| Aspect | Original Workflow | ReAct Workflow |
|--------|------------------|----------------|
| **Pattern** | Linear pipeline | Agentic loop |
| **Claude Calls** | 1 per lead | 1-5 per lead (avg ~3) |
| **Information Gathering** | Basic data only | Autonomous enrichment |
| **Decision Making** | Single-pass scoring | Iterative reasoning |
| **Transparency** | Limited | Full reasoning trace |
| **Accuracy** | Good | Higher (more context) |
| **Cost** | Lower | Higher (more API calls) |
| **Processing Time** | Faster | Slower (iterations) |

## Benefits

1. **Higher Accuracy:** More context → better scoring
2. **Autonomous Research:** Agent decides what to investigate
3. **Transparent Reasoning:** See agent's thought process
4. **Flexible:** Can add new tools without changing core logic
5. **Confident Decisions:** Agent only scores when ready

## Trade-offs

1. **Cost:** More API calls per lead (3x on average)
2. **Speed:** Slower due to iterations
3. **Complexity:** More complex workflow to maintain

## When to Use ReAct vs. Simple Pipeline

**Use ReAct when:**
- Lead quality is critical
- You have budget for extra API calls
- You need transparency in decision-making
- Leads require multi-source research

**Use Simple Pipeline when:**
- Processing large volumes quickly
- Budget is constrained
- Basic data is sufficient
- Speed is priority over accuracy

## Configuration

### Adjusting Max Iterations

In **Initialize ReAct Session** node, modify:

```javascript
const sessionState = {
  // ...
  max_iterations: 5, // ← Change this (recommended: 3-7)
  // ...
};
```

**Guidelines:**
- 3 iterations: Fast, basic research
- 5 iterations: Balanced (default)
- 7 iterations: Thorough, expensive

### Adding New Tools

1. **Define tool** in Initialize ReAct Session:

```javascript
const tools = [
  // ... existing tools
  {
    name: "check_reviews",
    description: "Searches for customer reviews and ratings",
    parameters: {
      company_name: "Company name to search for"
    }
  }
];
```

2. **Add route** in Route to Tool switch node:

```json
{
  "id": "check_reviews_condition",
  "leftValue": "={{ $json.current_action }}",
  "rightValue": "check_reviews",
  "operator": {
    "type": "string",
    "operation": "equals"
  }
}
```

3. **Create tool node:**

```javascript
// Tool: Check Reviews
const session = $input.item.json;
const companyName = session.current_action_input.company_name;

// Implement review search...
const reviewData = {...};

session.research_data.reviews = reviewData;
session.conversation_history.push({
  role: "user",
  content: `Observation from check_reviews tool:\n${observation}`
});

return [{ json: session }];
```

4. **Connect** tool node output to Merge Tool Results

## Production Deployment

### Moving from POC to Production

**Current POC limitations:**
- Sample company data (not real scraping)
- Simulated tool results (not real API calls)
- No error handling
- No rate limiting

**Production checklist:**

1. **Real Data Scraping:**
   - Implement HTML parsing in Parse Companies node
   - Use Cheerio or Puppeteer
   - Add pagination handling
   - Implement deduplication

2. **Real Tool Implementation:**
   - Replace simulated website checks with Puppeteer
   - Integrate social media APIs
   - Add Google News API
   - Implement error handling for each tool

3. **Rate Limiting:**
   - Add delays between Claude API calls
   - Implement retry logic with exponential backoff
   - Monitor API quotas

4. **Error Handling:**
   - Try/catch blocks in all tool nodes
   - Fallback responses when tools fail
   - Logging for debugging

5. **Caching:**
   - Cache website analysis (24hr TTL)
   - Cache social media data (12hr TTL)
   - Store in Redis or n8n database

6. **Monitoring:**
   - Track iteration counts
   - Monitor API costs
   - Alert on high failure rates
   - Dashboard for lead quality metrics

## Cost Analysis

### Estimated Costs (Claude Sonnet 3.5)

**Assumptions:**
- Input: ~2000 tokens per call (system prompt + conversation)
- Output: ~500 tokens per call
- Average: 3 iterations per lead
- Claude Sonnet 3.5 pricing: $3/MTok input, $15/MTok output

**Per Lead:**
- 3 calls × (2000 input + 500 output) = 6000 input + 1500 output tokens
- Input cost: (6000/1M) × $3 = $0.018
- Output cost: (1500/1M) × $15 = $0.0225
- **Total: ~$0.04 per lead**

**Per 1000 Leads:**
- **Cost: ~$40**

**Comparison:**
- Original workflow: ~$0.013 per lead (1 call)
- ReAct workflow: ~$0.04 per lead (3 calls avg)
- **3x more expensive, but higher quality**

## Monitoring and Optimization

### Key Metrics to Track

1. **Iteration Statistics:**
   - Average iterations per lead
   - Distribution of iterations (1, 2, 3, 4, 5)
   - Leads reaching max iterations (needs optimization)

2. **Tool Usage:**
   - Most frequently called tools
   - Rarely used tools (consider removing)
   - Tool success/failure rates

3. **Lead Quality:**
   - Distribution of fit scores
   - Conversion rate of qualified leads
   - Revenue from ReAct-qualified vs. simple-qualified leads

4. **Cost Efficiency:**
   - Cost per qualified lead
   - ROI of ReAct vs. simple approach
   - Break-even analysis

### Optimization Strategies

1. **Reduce Iterations:**
   - Provide more context upfront
   - Improve tool descriptions
   - Train agent to be more decisive

2. **Smart Tool Selection:**
   - Analyze which tools provide most value
   - Remove low-value tools
   - Combine similar tools

3. **Caching:**
   - Cache tool results for same company
   - Share results across similar companies
   - Reduce redundant API calls

4. **Batch Processing:**
   - Group similar companies
   - Pre-fetch common data
   - Parallel tool execution

## Troubleshooting

### Agent Not Calling final_score

**Symptom:** All leads reach max iterations

**Causes:**
- Unclear system prompt
- Tool descriptions too vague
- Agent stuck in research loop

**Solutions:**
- Improve system prompt clarity
- Add examples of when to call final_score
- Reduce max_iterations to force decisions
- Add time/cost awareness to prompt

### Parse Errors

**Symptom:** Leads marked with `parse_error: true`

**Causes:**
- Claude not returning valid JSON
- Unexpected response format
- Token limit exceeded

**Solutions:**
- Improve response format instructions
- Add JSON schema to prompt
- Increase max_tokens
- Add retry logic

### Tool Routing Failures

**Symptom:** Leads stuck in loop without tool execution

**Causes:**
- Typo in action name
- Missing switch condition
- Tool node disconnected

**Solutions:**
- Validate action names match tool names exactly
- Check all switch conditions
- Verify node connections

## Future Enhancements

1. **Multi-Agent Collaboration:**
   - Separate agents for research vs. scoring
   - Specialized agents per data source
   - Adversarial validation (one agent challenges another)

2. **Learning and Improvement:**
   - Track conversion rates per lead score
   - Retrain prompts based on successful deals
   - A/B test different reasoning strategies

3. **Advanced Tools:**
   - Competitor analysis tool
   - Market position assessment
   - Financial health check
   - Technology stack analysis
   - Employee satisfaction signals (Glassdoor)

4. **Autonomous Follow-up:**
   - Agent generates personalized outreach
   - Schedules follow-up based on signals
   - Adapts strategy based on responses

## References

- [ReAct Paper](https://arxiv.org/abs/2210.03629): "ReAct: Synergizing Reasoning and Acting in Language Models"
- [n8n Documentation](https://docs.n8n.io/): Workflow automation platform
- [Claude API Docs](https://docs.anthropic.com/): Anthropic Claude API

## Support

For questions or issues:
1. Check this guide first
2. Review workflow node notes
3. Check Claude API logs
4. Review example output in `/example-output-react.json`

---

**Version:** 1.0
**Last Updated:** 2025-10-22
**Workflow File:** `romanian-lead-scraper-react-agent.json`
