# GridWorks Project Setup Orchestrator

AI-powered automation system that transforms contract signatures into fully configured projects with intelligent risk analysis and custom mitigation tasks.

## What It Does

When a contract is signed, this system automatically:
- ✅ Analyzes project risk using AI + historical data
- ✅ Creates client and project records in Airtable
- ✅ Sets up ClickUp project with standard tasks
- ✅ Generates 6-8 custom mitigation tasks based on identified risks
- ✅ Sends professional email summary to project manager

**Time saved:** 30+ minutes per project  
**Value added:** Intelligent risk assessment + proactive project management

---

## System Architecture

**Platform:** Make.com (formerly Integromat)  
**AI Engine:** Claude Sonnet 4.5 (Anthropic)  
**Data Storage:** Airtable  
**Task Management:** ClickUp  
**Notifications:** Gmail

### High-Level Flow
```
Contract Signed (Webhook)
    ↓
Tool 1: AI Risk Analysis
    ↓
Tool 2: Create Project Infrastructure (Airtable + ClickUp)
    ↓
Tool 3: Add Custom Mitigation Tasks (called 6-8x)
    ↓
Tool 4: Send Email Summary
```

---

## Components

### Agent Orchestrator
Make AI Agents (New) coordinates all tools in sequence, intelligently passing data between them.

### Tool 1: Analyze Project Risk
- Queries historical project data from Airtable
- Uses Claude API to analyze new project vs historical patterns
- Identifies timeline, budget, and scope risks
- Generates specific, actionable mitigation tasks
- Returns: risk_score (0-100), risk_factors array, recommended_custom_tasks array

### Tool 2: Create Standard Project Setup
- Creates/updates client record in Airtable
- Creates project record with all details + risk data
- Creates ClickUp list for the project
- Adds 5-7 standard template tasks
- Returns: airtable_project_id, clickup_list_id, tasks_created

### Tool 3: Add Custom Tasks to Project
- Receives single task name from agent
- Creates high-priority task in ClickUp
- Agent calls this tool multiple times (once per recommended task)
- Returns: confirmation of task creation

### Tool 4: Send Email Summary
- Compiles project setup details
- Generates email with links to Airtable + ClickUp
- Sends via Gmail to project manager
- Returns: email delivery confirmation

---

## Key Features

### Intelligent Risk Analysis
- Compares proposed projects to historical data
- Identifies timeline compression (e.g., "6 weeks when similar projects averaged 10 weeks")
- Flags budget constraints relative to scope
- Detects vague requirements that lead to scope creep
- Assesses client risk factors (new relationship, tight deadline, etc.)

### Context-Specific Mitigation Tasks
NOT generic templates - AI generates tasks like:
- "Week 1, Day 1-2: Mandatory deliverables definition workshop - get written sign-off on exact page count, revision rounds, file formats"
- "Week 2, Friday: Budget checkpoint - review hours burned vs deliverables, flag if trending over"
- "Week 3, Monday: Mid-project scope revalidation call - confirm priorities if timeline pressure builds"

### Seamless Multi-System Integration
- Airtable = source of truth for client/project data
- ClickUp = execution layer for task management
- Data synchronized automatically
- Links between systems for easy navigation

---

## Technical Highlights

### Claude API Integration
- Model: claude-sonnet-4-5-20250929
- Handles JSON output parsing (strips markdown wrappers)
- Generates 5-8 high-quality mitigation tasks per project
- Uses historical project data for comparative analysis

### Agent Orchestration Pattern
- Agent calls Tool 3 multiple times automatically (once per array item)
- "Let AI Agent decide" for intelligent data flow between tools
- Explicit mapping for webhook data, agent-managed for tool outputs

### Error Handling
- Text parsers sanitize Claude JSON output
- Airtable single-select pre-populated to prevent field errors
- ClickUp OAuth reconnection on expiration
- Max cycles = 1 prevents duplicate task creation

---

## Demo Input

**Test via Postman POST to webhook:**
```json
{
  "company_name": "TechStartup Inc",
  "job_name": "Complete Rebrand",
  "client_first_name": "Mike",
  "client_last_name": "Chen",
  "client_email": "mike@techstartup.com",
  "project_type": "Rebrand",
  "budget": "15000",
  "timeline": "6",
  "project_description": "Complete rebrand with aggressive timeline, new client, vague requirements",
  "deliverables": "New website, brand guidelines, logo, marketing collateral",
  "recipient_email": "your-email@example.com"
}
```

**Output:**
- Risk score: ~75-85/100 (high risk due to tight timeline + vague scope)
- 6-8 custom mitigation tasks created
- Full project setup in Airtable + ClickUp
- Email summary delivered

---

## Requirements

### Make.com
- Pro plan or higher (for AI Agents feature)
- Airtable integration connected
- ClickUp integration connected
- Gmail integration connected

### Airtable
- Base with Clients + Projects + Historical Projects tables
- Fields configured (see ARCHITECTURE.md for schema)
- At least 5-10 historical projects for AI analysis

### ClickUp
- Workspace with Project Team Space
- Task template for standard tasks
- Active Projects folder

### Claude API
- Anthropic API access via Make.com
- Claude Sonnet 4.5 model available

---

## Installation

1. **Import Make.com scenarios** (4 scenarios total):
   - Agent - Project Setup Orchestrator
   - Tool 1 - Analyze Project Risk
   - Tool 2 - Create Standard Project Setup
   - Tool 3 - Add Custom Tasks to Project
   - Tool 4 - Send Email Summary

2. **Configure Airtable base:**
   - Create tables: Clients, Projects, Historical Projects
   - Set up fields (see ARCHITECTURE.md)
   - Populate 5-10 historical projects for comparison

3. **Set up ClickUp:**
   - Create task template with standard phases
   - Note template ID for Tool 2

4. **Connect integrations:**
   - Airtable OAuth
   - ClickUp OAuth
   - Gmail OAuth

5. **Configure agent:**
   - Add all 4 tools to orchestrator
   - Set workflow instructions
   - Map webhook inputs

6. **Test with Postman:**
   - Send sample project data
   - Verify all 4 tools execute
   - Check Airtable + ClickUp for created records

---

## Usage

### Production Trigger Options

**Option 1: Zapier + Dubsado**
- Trigger: "Project Status Updated" in Dubsado
- Filter: Status = "Contract Signed"
- Action: Webhook POST to Make orchestrator

**Option 2: Direct CRM Integration**
- Use Make.com's native integrations if available
- Trigger on contract signed event

**Option 3: Manual Trigger**
- Postman collection for quick project setup
- Useful for testing or one-off projects

### Customization

**Easy modifications:**
- Email template text
- Standard task template
- Risk score thresholds
- ClickUp priority levels

**Advanced modifications:**
- Claude analysis prompt (change risk criteria)
- Add additional tools (Slack notifications, budget tracking)
- Multi-stage approval workflows

---

## Lessons Learned

See [LESSONS_LEARNED.md](LESSONS_LEARNED.md) for:
- Claude JSON output handling
- Iterator issues in sub-scenarios
- Make.com field name conflicts
- "Let AI Agent decide" reliability
- Data flow architecture patterns

---

## Future Roadmap

### Agent 1: Proposal Intelligence (Pre-Signature)
- Analyze proposals BEFORE client signs
- Risk assessment during sales process
- Pricing recommendations based on historical data
- Higher ROI than post-signature automation

### Agent 3: Project Health Monitor
- Weekly analysis of active projects
- Budget burn rate alerts
- Timeline slip predictions
- Automated status reports

**Vision:** Complete project lifecycle automation from proposal → execution → monitoring

---

## Author

**Dan McKenzie**  
GridWorks Consulting  
AI & Automation for Creative Agencies

Built: February 2026  
Platform: Make.com + Claude Sonnet 4.5
