# Technical Architecture: Project Setup Orchestrator

## System Overview

**Architecture Pattern:** Event-driven microservices orchestrated by AI agent  
**Integration Platform:** Make.com  
**AI Engine:** Claude Sonnet 4.5 (Anthropic API)  
**Data Layer:** Airtable (source of truth)  
**Execution Layer:** ClickUp (task management)  
**Communication:** Gmail (notifications)

---

## Data Flow Architecture
```
┌─────────────────┐
│   Webhook       │ (Dubsado/Zapier/Postman)
│   Trigger       │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Make AI Agent Orchestrator (Module 4)  │
│  - Receives project data                │
│  - Coordinates tool execution           │
│  - Manages data flow between tools      │
└────────┬────────────────────────────────┘
         │
         ├──────► Tool 1: Risk Analysis
         │         Input: Project details
         │         Process: Claude API + Historical data
         │         Output: risk_score, risk_factors, custom_tasks
         │
         ├──────► Tool 2: Project Setup
         │         Input: Project details + Tool 1 outputs
         │         Process: Create Airtable + ClickUp records
         │         Output: airtable_id, clickup_id, task_count
         │
         ├──────► Tool 3: Add Custom Task (x6-8 times)
         │         Input: Single task + clickup_id
         │         Process: Create ClickUp task
         │         Output: Confirmation
         │
         └──────► Tool 4: Email Summary
                   Input: All previous outputs
                   Process: Compose + send email
                   Output: Delivery confirmation
```

---

## Component Specifications

### Webhook Module (Module 2)

**Type:** Custom Webhook (Make.com)  
**Method:** POST  
**Content-Type:** application/json

**Input Schema:**
```json
{
  "company_name": "string (required)",
  "job_name": "string (required)",
  "client_first_name": "string (required)",
  "client_last_name": "string (required)",
  "client_email": "string (required, email format)",
  "project_type": "string (required, enum: Website|Rebrand|E-commerce|Marketing)",
  "budget": "string (required, numeric)",
  "timeline": "string (required, numeric, weeks)",
  "project_description": "string (required)",
  "deliverables": "string (required)",
  "recipient_email": "string (required, email format)"
}
```

**Validation:**
- All fields required
- Email format validation
- project_type must match Airtable single-select options

---

### Agent Orchestrator (Module 4)

**Type:** Make AI Agents (New) - Beta feature  
**Model:** Agent orchestration (not Claude directly)

**Configuration:**
```yaml
workflow_instructions: |
  WORKFLOW:
  1. First, analyze project risk using historical data (Tool 1)
  2. Then create standard project setup with templates (Tool 2)
  3. If custom tasks were recommended, add them (Tool 3)
  4. Finally, send email summary to the PM (Tool 4)
  
  RULES:
  - Always call tools in this order

input_mappings:
  # From webhook (Module 2) - explicit mapping
  company_name: "{{2.company_name}}"
  job_name: "{{2.job_name}}"
  client_first_name: "{{2.client_first_name}}"
  client_last_name: "{{2.client_last_name}}"
  client_email: "{{2.client_email}}"
  project_type: "{{2.project_type}}"
  budget: "{{2.budget}}"
  timeline: "{{2.timeline}}"
  project_description: "{{2.project_description}}"
  deliverables: "{{2.deliverables}}"
  recipient_email: "{{2.recipient_email}}"

tools_attached:
  - Tool 1: Analyze Project Risk
  - Tool 2: Create Standard Project Setup
  - Tool 3: Add Custom Tasks to Project
  - Tool 4: Send Email Summary
```

**Agent Behavior:**
- Automatically loops Tool 3 for each item in `recommended_custom_tasks` array
- Stores all tool outputs in memory for subsequent tool calls
- Passes data between tools via "Let AI Agent decide" mechanism

---

## Tool 1: Analyze Project Risk

### Scenario Structure
```
Module 1: Start Scenario (Inputs)
    ↓
Module 2: Airtable - Search Records (Historical Projects)
    ↓
Module 6: Text Aggregator (Compile historical data)
    ↓
Module 3: Claude API CALL
    ↓
Module 12: Text Parser - Replace (Strip ```json)
    ↓
Module 13: Text Parser - Replace (Strip ```)
    ↓
Module 14: Text Parser - Replace (Strip "null")
    ↓
Module 7: Parse JSON
    ↓
Module 10: Return Output
```

### Input Schema
```yaml
client_name: text (required)
job_name: text (required)
project_type: text (required)
budget: text (required)
timeline: text (required)
project_description: text (multi-line, required)
deliverables: text (multi-line, required)
```

### Claude API Configuration

**Endpoint:** https://api.anthropic.com/v1/messages  
**Model:** claude-sonnet-4-5-20250929  
**Max Tokens:** 1000

**System Prompt:**
```
You are helping a project manager execute a signed project successfully by identifying risks and recommending mitigation tasks.

THE PROJECT IS ALREADY SIGNED - focus on execution strategy, not whether to take it.

PROJECT DETAILS:
Client: {{1.client_name}}
Project: {{1.job_name}}
Type: {{1.project_type}}
Budget: ${{1.budget}}
Timeline: {{1.timeline}} weeks
Description: {{1.project_description}}
Deliverables: {{1.deliverables}}

HISTORICAL DATA (for context):
{{6.text}}

YOUR JOB:
1. Identify risk factors this PM should monitor
2. Recommend SPECIFIC mitigation tasks to add to the project plan
3. Focus on ACTIONABLE steps, not warnings about what's already locked in

RISK FACTORS TO IDENTIFY:
- Tight timeline → Risk of rushed work or missed deadlines
- Limited budget → Risk of scope creep eating margin
- Vague deliverables → Risk of misaligned expectations
- New client → Risk of communication gaps
- Complex scope → Risk of technical challenges
- High stakes → Risk of client dissatisfaction

CUSTOM MITIGATION TASKS SHOULD:
- Prevent problems before they happen (proactive check-ins)
- Catch issues early (milestone reviews, budget checkpoints)
- Maintain alignment (scope clarification sessions)
- Build buffers (contingency planning)

EXAMPLES OF GOOD MITIGATION TASKS:
✅ "Week 1: Deliverables definition workshop - get client sign-off on specific page layouts, file formats, revision process"
✅ "Week 3: Budget burn review - confirm remaining scope fits available hours"
✅ "Bi-weekly status calls (Mondays 10am) - keep new client aligned, prevent surprises"
✅ "Week 5: Pre-launch contingency review - identify what we can defer if timeline slips"

❌ NOT: "Monitor budget carefully" (too vague)
❌ NOT: "Communicate with client" (that's standard)

RISK SCORE:
- Low (0-30): Few concerns, standard monitoring sufficient
- Medium (31-60): Some risk factors, add 2-3 mitigation tasks
- High (61-100): Multiple risk factors, add 4-6 mitigation tasks

Return valid JSON with NO formatting, NO backticks, NO markdown, NO code fences:

{
  "risk_score": <number 0-100>,
  "risk_factors": ["Specific risk to monitor 1", "Specific risk to monitor 2"],
  "recommended_custom_tasks": ["Specific mitigation task 1", "Specific mitigation task 2"]
}
```

### Text Parsing Pipeline

**Critical for handling Claude's markdown output:**

1. **Replace Module 1:**
   - Find: ` ```json ` (with backticks)
   - Replace: (empty)
   - Global: Yes

2. **Replace Module 2:**
   - Find: ` ``` ` (with backticks)
   - Replace: (empty)
   - Global: Yes

3. **Replace Module 3:**
   - Find: `null`
   - Replace: (empty)
   - Global: Yes

**Result:** Clean JSON ready for parsing

### Output Schema
```yaml
risk_score: number (0-100)
risk_factors: array[text]
recommended_custom_tasks: array[text]
```

### Execution Metrics
- Duration: ~15-25 seconds
- Claude API call: ~10-15 seconds
- Airtable query: ~1-2 seconds
- Text processing: <1 second

---

## Tool 2: Create Standard Project Setup

### Scenario Structure
```
Module 2: Start Scenario (Inputs)
    ↓
Module 4: Airtable - Search Records (Check if client exists)
    ↓
Module 5: Router (Client exists?)
    ├─ No → Module 7: Create Client Record
    └─ Yes → Skip
    ↓
Module 9: Airtable - Create Record (Project)
    ↓
Module 10: Airtable - Search Records (Get newly created project)
    ↓
Module 12: ClickUp - Create List
    ↓
Module 14: ClickUp - Get Template Tasks
    ↓
Module 16: Iterator (Loop through template tasks)
    ↓
Module 18: ClickUp - Create Task
    ↓
Module 22: Return Output
```

### Input Schema
```yaml
# From webhook
client_name: text
job_name: text
client_first_name: text
client_last_name: text
client_email: text
project_type: text (single select)
budget: text
timeline: text
project_description: text (multi-line)
deliverables: text (multi-line)

# From Tool 1 (via agent)
risk_score: number
risk_factors: array[text]
recommended_custom_tasks: array[text]
```

### Airtable Schema

**Clients Table:**
```yaml
fields:
  - Name: text (primary)
  - Client Status: single select (Onboarding, Active, Inactive)
  - First Name: text
  - Last Name: text
  - Email: email
  - Projects: linked records (to Projects table)
```

**Projects Table:**
```yaml
fields:
  - Name: text (primary, computed from client + job)
  - Client: linked record (to Clients table)
  - Project Type: single select (Website, Rebrand, E-commerce, Marketing, Branding)
  - Budget: currency
  - Timeline Weeks: number
  - Project Description: long text
  - Deliverables: long text
  - Risk Score: number
  - Risk Factors: long text (formatted with newlines via join())
  - AI Custom Tasks: long text (formatted with newlines via join())
  - ClickUp List ID: text
  - Contract Signed Date: date
  - Project Start Date: date (formula: addDays(Contract Signed Date, 7))
  - Project Status: single select (Discovery, Planning, Execution, Closure)
```

**Risk Factors Formatting:**
```javascript
join({{1.risk_factors[]}}; newline)
```
Result: Each risk on its own line for readability

**AI Custom Tasks Formatting:**
```javascript
join({{1.recommended_custom_tasks[]}}; newline)
```
Result: Each task on its own line

### ClickUp Configuration

**List Creation:**
- Name: `{{1.client_name}} - {{1.job_name}}`
- Folder: Active Projects
- Space: Project Team Space

**Template Tasks:**
Standard template includes 5-7 phases:
1. Planning (with subtasks)
2. Execution (with subtasks)
3. Closure (with subtasks)
4. Empty (for custom tasks to be added)

### Output Schema
```yaml
airtable_project_id: text (record ID)
clickup_list_id: text (list ID)
tasks_created: number (count of standard tasks)
clickup_list_url: text (optional)

# Pass-through from Tool 1
risk_score: number
risk_factors: array[text]
recommended_custom_tasks: array[text]
```

**Note:** `recommended_custom_tasks` MUST be in return output as array so agent can loop Tool 3

### Execution Metrics
- Duration: ~10-15 seconds
- Airtable operations: 3-4 calls
- ClickUp operations: 8-10 calls (list + tasks)

---

## Tool 3: Add Custom Tasks to Project

### Scenario Structure
```
Module 2: Start Scenario (Inputs)
    ↓
Module 6: ClickUp - Create Task
    ↓
Module 8: Return Output
```

**Simplified architecture - no Iterator needed**

### Input Schema
```yaml
clickup_list_id: text (required, from Tool 2)
task_name: text (required, single task from agent)
```

### Agent Calling Pattern

**The agent receives this from Tool 1:**
```json
{
  "recommended_custom_tasks": [
    "Week 1, Day 1-2: Task 1...",
    "Week 1, Day 3: Task 2...",
    "Week 2, Friday: Task 3...",
    ...
  ]
}
```

**The agent automatically:**
1. Extracts array from Tool 1 output
2. Calls Tool 3 with first task → Creates 1 ClickUp task
3. Calls Tool 3 with second task → Creates 1 ClickUp task
4. Repeats for all 6-8 tasks in the array

**Why this works:**
- Agent has built-in looping logic when tool expects single item but receives array
- No Iterator needed in the tool itself
- Cleaner, more reliable than sub-scenario Iterators

### ClickUp Task Configuration
```yaml
list_id: "{{1.clickup_list_id}}"
name: "{{1.task_name}}"
priority: "high"
content: "AI-recommended task"
status: "not started"
```

### Scenario Settings

**CRITICAL:** Max number of cycles = 1

**Why:** Tool creates ONE task per call. Agent handles the looping. Setting cycles >1 would create duplicates.

### Output Schema
```yaml
custom_tasks_created: number (always 1)
task_names: text (the task that was created)
```

### Execution Metrics (per call)
- Duration: ~1-2 seconds
- ClickUp API call: 1 task creation
- Called 6-8 times per project by agent

---

## Tool 4: Send Email Summary

### Scenario Structure
```
Module 2: Start Scenario (Inputs)
    ↓
Module 3: Gmail - Send Email
    ↓
Module 5: Return Output
```

### Input Schema
```yaml
# From webhook (via agent)
client_name: text
job_name: text
recipient_email: email

# From Tool 1 (via agent)
risk_score: number

# From Tool 2 (via agent)
airtable_project_id: text
clickup_list_id: text
tasks_created: number

# From Tool 3 executions (aggregated by agent)
custom_tasks_created: number (sum of all Tool 3 calls)
```

### Email Template

**Subject:**
```
New Project Setup Complete: {{1.client_name}} - {{1.job_name}}
```

**Body:**
```
Project setup is complete and ready for your team.

CLIENT: {{1.client_name}}
PROJECT: {{1.job_name}}

SETUP SUMMARY:
- Risk Score: {{1.risk_score}}/100
- Standard Tasks Created: {{1.tasks_created}}
- Custom AI Tasks Created: {{1.custom_tasks_created}}

LINKS:
- Airtable Project: https://airtable.com/[baseID]/[tableID]/{{1.airtable_project_id}}
- ClickUp List: https://app.clickup.com/[teamID]/[spaceID]/[listID]/{{1.clickup_list_id}}

The project is now ready for team assignment and execution.
```

### Gmail Configuration
- Connection: OAuth authenticated
- To: `{{1.recipient_email}}`
- From: Authenticated account
- Format: Plain text

### Output Schema
```yaml
email_sent: boolean
recipient: email
subject: text
```

### Execution Metrics
- Duration: ~2-3 seconds
- Gmail API call: 1 send operation

---

## Error Handling Strategy

### Claude API Failures

**Issue:** Timeout or rate limit  
**Detection:** Module 3 error in Tool 1  
**Handling:**
- Automatic retry (Make.com built-in)
- Max retries: 2
- Backoff: 5 seconds

**Mitigation:**
- Max tokens: 1000 (prevents excessive generation time)
- Timeout: 60 seconds

### Airtable Field Validation

**Issue:** Single-select field receives unlisted value  
**Error:** `[422] Insufficient permissions to create new select option`

**Prevention:**
- Pre-populate all project_type options in Airtable field settings
- Values: Website, Rebrand, E-commerce, Marketing, Branding

**Detection:** Module 9 error in Tool 2

### ClickUp OAuth Expiration

**Issue:** `[401] OAUTH_018: Oauth token not found`  
**Detection:** Module 6 error in Tool 3

**Resolution:**
1. Open Tool 3 scenario
2. Click ClickUp module
3. Reconnect OAuth
4. Retest

**Prevention:**
- Regular token refresh (every 30 days)
- Monitor Make.com connection health

### Agent Data Flow Issues

**Issue:** Field shows null when it should have value  
**Common Cause:** "Let AI Agent decide" unchecked in tool configuration

**Detection:** Check Airtable/ClickUp for missing data

**Resolution:**
1. Open orchestrator → Module 4
2. Check tool input configuration
3. Verify "Let AI Agent decide" is checked for Tool 1 outputs
4. Save and retest

---

## Performance Optimization

### Execution Time Breakdown
```
Total: 45-60 seconds

Webhook receive:           <1s
Agent initialization:      1-2s
Tool 1 execution:         15-25s
  └─ Claude API:          10-15s
  └─ Airtable query:       1-2s
  └─ Text parsing:         <1s
Tool 2 execution:         10-15s
  └─ Airtable ops:         3-5s
  └─ ClickUp list:         2-3s
  └─ ClickUp tasks:        5-7s
Tool 3 executions:        6-12s
  └─ 6-8 tasks × 1-2s each
Tool 4 execution:          2-3s
  └─ Gmail send:           2-3s
```

### Bottlenecks

**Claude API (10-15s):**
- Largest single operation
- Cannot parallelize (sequential by design)
- Mitigation: Optimize prompt for faster generation

**ClickUp task creation (5-12s):**
- Multiple API calls (standard + custom tasks)
- Could be parallelized but Make.com limitation
- Mitigation: Batch API if ClickUp supports

### Scaling Considerations

**Current capacity:**
- ~120 projects per hour (45-60s per project)
- Make.com operation limits apply

**To scale beyond 500 projects/month:**
- Consider Make.com Pro+ plan (more operations)
- Implement queuing system for high-volume periods
- Monitor Claude API rate limits

---

## Security & Compliance

### Data Handling

**Sensitive Data:**
- Client contact information (PII)
- Project budgets (financial data)
- Email addresses

**Storage:**
- Airtable: Encrypted at rest
- ClickUp: Encrypted at rest
- Make.com: Temporary processing only (not stored)

**Transmission:**
- All API calls over HTTPS
- OAuth 2.0 for authentication
- No data logged in Make.com execution history

### Access Control

**Make.com Scenarios:**
- Owner: Single admin account
- Sharing: Disabled
- OAuth connections: Individual per integration

**Airtable:**
- Base permissions: Editor access required
- API key: Stored securely in Make.com connections

**ClickUp:**
- Workspace permissions: Admin or higher
- OAuth scope: read/write tasks, lists

### Compliance Considerations

**GDPR:**
- Client data processed lawfully (contract execution)
- Data minimization (only necessary fields)
- Right to erasure: Manual deletion from Airtable required

**Data Retention:**
- Airtable: Indefinite (until manually deleted)
- ClickUp: Indefinite (until manually deleted)
- Make.com: Execution logs 30 days

---

## Monitoring & Maintenance

### Health Checks

**Daily:**
- Verify orchestrator scenario is ON
- Check for execution errors in Make.com dashboard

**Weekly:**
- Review error email notifications
- Verify OAuth connections active
- Test with sample project

**Monthly:**
- Refresh ClickUp OAuth token
- Review Claude API usage/costs
- Update historical projects in Airtable

### Key Metrics to Monitor
```yaml
Execution Success Rate: Target >95%
Average Execution Time: Target <60s
Tool 1 (Claude) Success: Target >98%
Tool 2 (Airtable+ClickUp) Success: Target >99%
Tool 3 (Per-task) Success: Target >99%
Email Delivery: Target 100%
```

### Common Maintenance Tasks

**Quarterly:**
- Update Claude prompt based on new risk patterns
- Add new project types to Airtable single-select
- Refresh historical project data
- Review and optimize standard task template

**As Needed:**
- Reconnect expired OAuth tokens
- Update email template
- Adjust risk scoring thresholds
- Add new mitigation task patterns

---

## Testing Strategy

### Unit Testing (Individual Tools)

**Tool 1:**
```json
// Test Input
{
  "client_name": "Test Corp",
  "job_name": "Test Project",
  "project_type": "Website",
  "budget": "10000",
  "timeline": "8",
  "project_description": "Standard project",
  "deliverables": "Website, branding"
}

// Expected Output
{
  "risk_score": 30-50,
  "risk_factors": [array of 2-4 items],
  "recommended_custom_tasks": [array of 3-5 items]
}
```

**Tool 2:**
```json
// Test Input (includes Tool 1 outputs)
{
  ...webhook fields,
  "risk_score": 45,
  "risk_factors": ["Risk 1", "Risk 2"],
  "recommended_custom_tasks": ["Task 1", "Task 2"]
}

// Expected Output
{
  "airtable_project_id": "recXXXXXXXXXXXXXX",
  "clickup_list_id": "901XXXXXXXXX",
  "tasks_created": 5-7
}
```

**Tool 3:**
```json
// Test Input
{
  "clickup_list_id": "901XXXXXXXXX",
  "task_name": "Week 1: Test task"
}

// Expected Output
{
  "custom_tasks_created": 1,
  "task_names": "Week 1: Test task"
}
```

**Tool 4:**
```json
// Test Input (all previous outputs)
{
  ...all fields from Tools 1, 2, 3
}

// Expected Output
{
  "email_sent": true,
  "recipient": "test@example.com",
  "subject": "New Project Setup Complete: ..."
}
```

### Integration Testing (Full Orchestrator)

**Test Case 1: High-Risk Project**
```json
{
  "project_type": "Rebrand",
  "budget": "15000",
  "timeline": "6",
  "project_description": "Complete rebrand, tight timeline, new client"
}
```
Expected: Risk score 70-90, 6-8 custom tasks

**Test Case 2: Low-Risk Project**
```json
{
  "project_type": "Website",
  "budget": "25000",
  "timeline": "12",
  "project_description": "Standard website, established client"
}
```
Expected: Risk score 20-40, 2-4 custom tasks

**Test Case 3: Edge Case - Minimal Budget**
```json
{
  "budget": "5000",
  "timeline": "16"
}
```
Expected: Flags budget as tight, recommends scope reduction tasks

### Validation Checklist

After each test execution, verify:
- [ ] Airtable client record created or found
- [ ] Airtable project record created with all fields populated
- [ ] Risk score between 0-100
- [ ] Risk factors array has 2-8 items
- [ ] AI custom tasks array has 2-8 items
- [ ] ClickUp list created
- [ ] Standard tasks (5-7) created in ClickUp
- [ ] Custom tasks (matching array length) created in ClickUp
- [ ] Email received at recipient address
- [ ] Email contains correct links to Airtable + ClickUp
- [ ] No error emails received

---

## Deployment Checklist

### Pre-Deployment

- [ ] All 4 tools tested standalone
- [ ] Historical projects populated in Airtable (minimum 10)
- [ ] Airtable fields configured correctly
- [ ] ClickUp template created
- [ ] All OAuth connections active
- [ ] Claude API access confirmed
- [ ] Email template reviewed

### Deployment Steps

1. [ ] Import all 4 scenarios to Make.com
2. [ ] Configure webhook URL in orchestrator
3. [ ] Add all 4 tools to agent
4. [ ] Map webhook inputs in agent
5. [ ] Set "Let AI Agent decide" for tool outputs
6. [ ] Test with Postman (3 different scenarios)
7. [ ] Verify Airtable + ClickUp outputs
8. [ ] Confirm email delivery
9. [ ] Turn orchestrator scenario ON
10. [ ] Document webhook URL for production trigger

### Post-Deployment

- [ ] Monitor first 10 executions closely
- [ ] Collect execution time metrics
- [ ] Review Claude-generated tasks for quality
- [ ] Get PM feedback on email format
- [ ] Adjust risk scoring if needed
- [ ] Update documentation with production URL

---

## Troubleshooting Guide

### Issue: No custom tasks created

**Check:**
1. Tool 1 execution - did it return `recommended_custom_tasks` array?
2. Tool 3 configuration - is max cycles set to 1?
3. Agent logs - did it call Tool 3 multiple times?
4. ClickUp - check "Empty" section for tasks

### Issue: Risk score always null

**Check:**
1. Tool 2 inputs - is `risk_score` declared as input parameter?
2. Agent Tool 2 config - is "Let AI Agent decide" checked for risk_score?
3. Tool 1 return output - is risk_score included?

### Issue: Duplicate tasks created

**Check:**
1. Tool 3 scenario settings - max cycles should be 1, not 10
2. Agent execution count - should call Tool 3 exactly N times where N = array length

### Issue: Claude returns invalid JSON

**Check:**
1. Text parser modules are present after Claude call
2. Parse JSON module handles stripped output
3. Claude prompt includes "no markdown" instructions

---

This architecture has been battle-tested through multiple iterations and handles the complexity of AI orchestration, multi-system integration, and reliable data flow. The key innovations are the text parsing pipeline for Claude output and the single-task pattern for Tool 3 to avoid Iterator issues in sub-scenarios.
