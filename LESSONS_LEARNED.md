{...}
```

Example of what TO do:
{...}
```

**What doesn't work:**
- Expecting 100% compliance even with perfect prompts
- Using example JSON with markdown (Claude copies the format)
- Relying on "I understand" responses from Claude

**Best Practice:**
1. Write the clearest possible prompt
2. Always add text parsing pipeline regardless
3. Test with multiple runs to verify consistency

### Historical Data Context

**Impact on Quality:**
```
With 0 historical projects:
- Generic risk analysis
- Vague recommendations
- No comparative baseline

With 5-10 historical projects:
- Specific comparisons ("similar projects took X weeks")
- Data-backed recommendations
- Identifies patterns

With 20+ historical projects:
- Sophisticated pattern recognition
- Trend analysis
- Accurate time/budget predictions
```

**Best Practice:** Seed historical data before deploying:
```yaml
minimum_for_demo: 5-10 projects
recommended: 15-20 projects
optimal: 30+ projects with outcomes labeled

fields_needed:
  - project_type
  - budget (actual)
  - timeline (actual)
  - deliverables
  - outcome (Success/Struggled/Failed)
  - lessons_learned
```

### Claude Configuration

**Optimal Settings:**
```yaml
model: claude-sonnet-4-5-20250929
max_tokens: 1000  # Prevents excessive generation time
temperature: 1.0  # Default, good for analysis
```

**Don't:**
- Use Haiku for complex analysis (too simple)
- Set max_tokens too low (<500 for risk analysis)
- Use extremely low temperature (reduces creativity in mitigation tasks)

---

## Agent Orchestration Patterns

### "Let AI Agent Decide" vs Explicit Mapping

**Decision Matrix:**

| Data Source | Data Type | Use "Let AI Agent Decide"? |
|-------------|-----------|---------------------------|
| Webhook/trigger (Module 2) | Any | ❌ NO - Map explicitly |
| Previous tool output | Array | ✅ YES - Agent handles well |
| Previous tool output | Complex object | ✅ YES - Agent extracts correctly |
| Previous tool output | Simple number/string | ⚠️ MAYBE - Test and verify |
| Previous tool, critical value | Any | ❌ NO - Explicit or pass-through |

**Example Configuration:**
```yaml
Tool 2 Inputs:

# From webhook - explicit mapping
client_name: {{2.company_name}}
project_type: {{2.project_type}}
budget: {{2.budget}}

# From Tool 1 - let agent decide
risk_score: ☑️ Let AI Agent decide
risk_factors: ☑️ Let AI Agent decide
recommended_custom_tasks: ☑️ Let AI Agent decide
```

### Tool Call Sequencing

**Workflow Instructions That Work:**
```
WORKFLOW:
1. First, analyze project risk using historical data (Tool 1)
2. Then create standard project setup with templates (Tool 2)
3. If custom tasks were recommended, add them (Tool 3)
4. Finally, send email summary to the PM (Tool 4)

RULES:
- Always call tools in this order
```

**What the agent understands:**
- Sequential keywords: "First", "Then", "Finally"
- Conditional logic: "If custom tasks were recommended"
- Explicit ordering: "1, 2, 3, 4"

**What to avoid:**
- Vague instructions: "Set up the project somehow"
- Implicit dependencies: Not mentioning that Tool 2 needs Tool 1 data
- Complex branching: Agent handles simple conditionals only

---

## Architecture Patterns That Work

### Data Flow Best Practices

**Centralized Data Repository:**
```
Airtable = Source of Truth
  ↓
Make.com = Processing Layer
  ↓
ClickUp = Execution Layer
```

**Benefits:**
- Clear responsibility per system
- Easy reporting from Airtable
- Task management isolated in ClickUp
- Make.com doesn't store data

### Tool Design Principles

**Single Responsibility:**
```
✅ GOOD:
Tool 1: Risk Analysis (one job)
Tool 2: Project Setup (one job)
Tool 3: Add Custom Task (one job)

❌ BAD:
Tool 1: Risk Analysis + Project Setup + Email
```

**Stateless Operations:**
```
✅ GOOD:
Input: Project data
Process: Create records
Output: Confirmation
(No stored state between calls)

❌ BAD:
Track global counters
Maintain session state
Depend on previous execution context
```

**Clear Inputs/Outputs:**
```
✅ GOOD:
inputs:
  - clickup_list_id: text (required)
  - task_name: text (required)

outputs:
  - task_created: boolean
  - task_id: text

❌ BAD:
inputs:
  - data: object (vague)

outputs:
  - result: text (unclear)
```

---

## Common Gotchas & Quick Fixes

### Issue: Iterator + Sub-Scenario = First Item Only
**Fix:** Redesign tool to accept single item, let agent loop

### Issue: Claude JSON wrapped in Markdown
**Fix:** Always add text parser pipeline after Claude

### Issue: "Let AI Agent Decide" Unchecked
**Fix:** Verify checkboxes in agent tool configuration

### Issue: Airtable Single-Select Error
**Fix:** Pre-populate all values in field settings

### Issue: Field Name Won't Map
**Fix:** Try a different field name (avoid generic names)

### Issue: Duplicate Tasks Created
**Fix:** Check Tool 3 max cycles = 1, not 10

### Issue: NULL Values in Airtable
**Fix:** Verify input declared in receiving tool + "Let AI Agent decide" checked

### Issue: OAuth Token Expired
**Fix:** Reconnect integration in tool configuration

### Issue: Agent Doesn't Call Tool
**Fix:** Check workflow instructions are clear and sequential

### Issue: Wrong Data Passed Between Tools
**Fix:** Review pass-through pattern, add explicit return outputs

---

## What Would We Do Differently Next Time?

### Design Phase

**Do First:**
1. ✅ Map complete data flow architecture before building
2. ✅ Design Airtable schema with automation in mind
3. ✅ Identify pass-through data requirements early
4. ✅ Choose field names carefully (avoid conflicts)
5. ✅ Plan text parsing pipeline from the start

**Avoid:**
1. ❌ Building tools in isolation without considering data flow
2. ❌ Trusting LLM formatting instructions
3. ❌ Using Iterator in sub-scenarios
4. ❌ Generic field names like "name", "id", "client"

### Build Phase

**Test Strategy:**
1. ✅ Test each tool standalone FIRST
2. ✅ Verify Claude output with text parsers
3. ✅ Check execution bundles at every step
4. ✅ Use meaningful test data (not "test test test")

**Integration:**
1. ✅ Add one tool at a time to agent
2. ✅ Verify data flow after each addition
3. ✅ Keep detailed notes on what works/doesn't

### Production

**Monitoring:**
1. ✅ Set up error email notifications
2. ✅ Review execution history weekly
3. ✅ Track success rate metrics
4. ✅ Collect user feedback on AI-generated tasks

---

## Key Takeaways

**Technical:**
1. Never trust LLM output formatting - always sanitize programmatically
2. Iterators don't work in sub-scenarios - redesign for single-item processing
3. "Let AI Agent decide" is powerful but not 100% reliable
4. Make.com has field name quirks - use specific, descriptive names
5. Pass-through pattern is essential for multi-tool workflows

**Architectural:**
1. Keep tools simple, stateless, and single-purpose
2. Airtable = source of truth, ClickUp = execution layer
3. Agent orchestrates, tools execute
4. Design data flow before writing code
5. Test standalone before integration

**Process:**
1. Read execution bundles, don't assume
2. Verify "Let AI Agent decide" checkboxes
3. Document gotchas as you find them
4. Build incrementally, test constantly
5. Historical data dramatically improves AI quality

---

**Most Important Lesson:**

The complexity isn't in making it work once - it's in making it work reliably 100 times. Every "quick shortcut" (trusting Claude formatting, using Iterator in sub-scenarios, skipping text parsing) came back to bite us. The extra effort to do things properly from the start saves hours of debugging later.

**Second Most Important Lesson:**

AI agents are powerful but imperfect. Design your architecture to be robust against agent inconsistencies. Explicit mappings, pass-through patterns, and validation layers make the system reliable even when the AI makes unexpected choices.

---

This knowledge represents ~20 hours of debugging and iteration compressed into patterns you can apply immediately to your next Make.com + AI project.
