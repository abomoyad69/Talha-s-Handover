# Talha-s-Handover

## Runtime System - Navigation & Overview Guide

> **Last Updated:** 29/10/2025  
> **Author:** Talha  
> **Status:** Active  

This document serves as your starting point for Runtime system knowledge. It provides high-level context and directs you to detailed documentation for specific topics.

## Quick Navigation

### System Overview
- [What is Runtime](#what-is-runtime)
- [Current Status](#current-status-2025)
- [Key Stakeholders](#key-stakeholders)
- [Major Clients](#major-clients--projects)

### Technical Architecture
- [Technical Reality](#the-technical-reality)
- [Architecture Overview](#architecture--design-considerations)
- [Technology Stack](#technology-stack)
- [Development Philosophy](#development-philosophy)
- [Core Components](#key-components)

### Core Documentation
- [Runtime Concepts](runtime/concepts/)
  - [Group Index](runtime/concepts/group-index.md) - Data structure & record tracking
  - [Family Level](runtime/concepts/family-level.md) - Access levels & view management
  - [Landing Page](runtime/concepts/landing-page.md) - Landing Page & Private Survey

### Development
- [Debugging Guides](runtime/debugging-shortcuts/)
  - [Completion Issues](runtime/debugging-shortcuts/completion.md)
  - [Execute All Rules](runtime/debugging-shortcuts/execute-all-rules.md)
  - [Expressions](runtime/debugging-shortcuts/expressions.md)
- [How To Guides](runtime/how-to/)
  - [Add Feature](runtime/how-to/add-feature.md)
  - [Custom Development](runtime/how-to/custom-development.md)
  - [Fix Bugs](runtime/how-to/fix-bugs.md)

### Process & Team
- [Release Management](release-management/)
  - [Company Process](release-management/company-release.md)
  - [Client Process](release-management/client-release.md)
- [Team Directory](reference/contacts.md)

### Tools & Resources
- [Development Tools](reference/tools-I-use.md)
- [Common Issues](reference/recurring-issues.md)
- [Web Development](training/web.dev.md)

### Additional Resources
- [Known Bugs & Limitations](#known-bugs--limitations)
- [Anti-Patterns](#anti-patterns-what-not-to-do)
- [Performance Benchmarks](#performance-benchmarks)
- [Glossary](#glossary)

---

## System Context & Status

### What is Runtime?
A dynamic form/survey engine that:
- Renders complex surveys from metadata
- Executes business rules and validations
- Handles data collection across multiple channels

### Current Status (2025)
- **Age**: 12 years (since 2013)
- **Phase**: Active maintenance & development
- **Classification**: Legacy system
- **Future**: Planned for eventual replacement

### Key Stakeholders
- **Primary Users**: Departments of Statistics
- **Development**: AL-Khawarizmi Team
- **Support**: See [Team Directory](reference/contacts.md)

### Major Clients & Projects
- NPC (Qatar)
- RAK
- SHJ
- Economic Survey
- DOS
Each client has specific workflows detailed in [Client Release Process](release-management/client-release.md)

---

## What Runtime Actually Is

### The Technical Reality

Runtime is essentially a **form/survey library** similar to SurveyJS in concept, but:
- Built with older technologies (EJS, jQuery, Vanilla JS)
- **Extremely tightly coupled** architecture
- Focus on the **form library portion only**

## Architecture & Design Considerations

### Technical Characteristics
- Built with EJS, jQuery, and vanilla JavaScript
- Monolithic architecture with tight coupling
- Performance-oriented design choices

### Key Technical Challenges

**Tight Coupling Impact:**
- Components are heavily interdependent
- Changes require system-wide testing
- Debugging requires broad system knowledge

**Why Understanding This Matters:**
1. Always check similar implementations before adding features
2. Test changes extensively across different survey types
3. Consult Jamil for system-wide impact assessment

### Development Philosophy
1. **Think Static First**: Start with simple, static solutions before adding complexity
2. **Follow Existing Patterns**: Avoid creating new patterns when similar ones exist
3. **Document Changes**: Maintain clear records of modifications for future reference

### What It Is To Me (Personal Perspective)

<!-- Your honest perspective after 5 years -->
<!-- This helps the next person understand the emotional/practical reality -->

**The Good:**
- [What you like about working with it]

**The Challenging:**
- [What makes it difficult]
- [What frustrated you]

**Lessons Learned:**
- [Key insights from 5 years of working with this system]

---

## Technology Stack

### Core Technologies
- **EJS (Embedded JavaScript Templates)**: Used for survey rendering and templating
- **jQuery**: Extensive use for DOM manipulation, events, and AJAX
- **Vanilla JavaScript**: ES5 with some ES6 features, needs wide browser support

### Tools You'll Need
- **Development**: Any tools from [Tools I Use](reference/tools-I-use.md)
- **Database**: Work with Rasha or Saleh for any DB changes
- **Deployment**: Coordinate with Ahmad Naser + Mustafa Alyousef (DevOps team)

### Browser Support
All modern browsers must be supported, with special attention to:
- Chrome
- Firefox
- Safari (iOS especially for field teams)
- Edge

### Development Process
```mermaid
flowchart LR
    A[Local Development] -->|PR| B[QA Environment]
    B -->|Approved| C[Staging]
    C -->|Final Check| D[Production]
```

---

## Architecture

### High-Level Overview

<!-- A simple diagram or description of how Runtime is structured -->
<!-- Even ASCII art is fine! -->

```
[Draw or describe the architecture here]

Example:
User Browser
    ↓
Survey Container (EJS Template)
    ↓
Runtime Core (JS)
    ├── Event Manager (jQuery)
    ├── State Manager
    ├── Expression Engine
    └── Validation Layer
    ↓
Data Output (JSON)
```

### Request/Data Flow

1. [Step 1: How a survey is loaded]
2. [Step 2: How user interactions are handled]
3. [Step 3: How data is processed]
4. [Step 4: How submission works]

### Key Components

#### Component 1: [Name]
- **Purpose:** [What it does]
- **Location:** `[file path]`
- **Key functions:**
  - `function1()`: [What it does]
  - `function2()`: [What it does]

#### Component 2: [Name]
- **Purpose:** [What it does]
- **Location:** `[file path]`
- **Key functions:**
  - `function1()`: [What it does]

<!-- Add more components as needed -->

---

## Getting Started

### Local Development Setup

#### Prerequisites
- [Software/tools needed]
- [Versions required]

#### Setup Steps

1. **Clone the repository**
   ```bash
   [git clone command]
   ```

2. **Install dependencies**
   ```bash
   [install commands]
   ```

3. **Configuration**
   - Copy `[config file]` to `[location]`
   - Update settings:
     - [Setting 1]
     - [Setting 2]

4. **Run locally**
   ```bash
   [run command]
   ```
   
   Access at: `[URL]`

#### Troubleshooting Setup
<!-- Common setup issues -->
- **Issue:** [Problem]
  - **Solution:** [Fix]

---

## Core Concepts

### 1. Group Index and Data Persistence
See detailed documentation in [`runtime/concepts/group-index.md`](runtime/concepts/group-index.md)

- Core concept for tracking record location in survey hierarchy
- Critical for rule targeting and data relationships
- See implementation examples and stories in the detailed doc

### 2. Family-level View
See detailed documentation in [`runtime/concepts/family-level.md`](runtime/concepts/family-level.md)

- Controls visibility scope for different user types
- Critical for CallCenter and WebLink functionality
- Contains view/data access diagrams and implementation notes

### 3. Expressions System
See cheatsheet in [`runtime/debugging-shortcuts/expressions.md`](runtime/debugging-shortcuts/expressions.md)

> **⚠️ CRITICAL:** This is one of the most important and unique parts of Runtime

#### What Are Expressions?

**Business explanation:**
<!-- Explain to a non-technical person what expressions let users do -->

**Technical explanation:**
<!-- Explain how expressions actually work under the hood -->

#For full expression syntax, examples, and debugging tips, see:
- [Expression Cheatsheet](runtime/debugging-shortcuts/expressions.md)

#### How Expressions Are Parsed

<!-- This is CRITICAL technical knowledge -->

**The parsing flow:**
1. [Step 1 in parsing]
2. [Step 2 in parsing]
3. [Result/output]

**Code location:** `[file path, line numbers if possible]`

**Key functions:**
- `parseExpression()`: [What it does]
- `evaluateExpression()`: [What it does]

#### Expression Context & Variables

<!-- What variables/data are available in expressions? -->

Available in expressions:
- `[variable1]`: [Description]
- `[variable2]`: [Description]

#### Common Expression Patterns

**Pattern 1: Conditional Visibility**
```javascript
// Use case: [When to use this]
[example code]
```

**Pattern 2: Dynamic Values**
```javascript
// Use case: [When to use this]
[example code]
```

**Pattern 3: Calculations**
```javascript
// Use case: [When to use this]
[example code]
```

#### Expression Performance

**What makes expressions slow:**
- [Factor 1]
- [Factor 2]

**Optimization tips:**
- [Tip 1]
- [Tip 2]

#### Expression Debugging

**How to see what's being evaluated:**
<!-- Your debugging techniques -->
- [Technique 1]
- [Technique 2]

**Common error messages:**
- `"[Error message]"`: Means [explanation] → Fix: [solution]
- `"[Error message]"`: Means [explanation] → Fix: [solution]

#### Expression Gotchas & Edge Cases

<!-- All the weird things you've discovered -->
- [Gotcha 1 with example]
- [Gotcha 2 with example]

#### Real-World Expression Examples

**Example 1: [Description]**
```javascript
// Context: [When this is used]
// Survey: [Which survey/client uses this]

[actual expression code]

// Explanation:
// [Line-by-line explanation of what this does]
```

**Example 2: [Description]**
<!-- Add more complex real examples -->

---

### 2. State Management (Visible/Enable)

> **⚠️ CRITICAL:** Complex area - visible/enable logic affects everything

#### How State Works in Runtime

<!-- Since this isn't React/Vue, how IS state managed? -->

**State storage:**
- [Where is state stored? Global object? DOM? Other?]

**State updates:**
- [How does state get updated?]
- [Is it reactive? Event-driven?]

#### The Visible Property

**What it controls:**
- [What happens when visible=true vs false]

**How visible is evaluated:**
```javascript
// [Code or explanation]
```

**Visible state flow:**
1. [Step 1]
2. [Step 2]
3. [Result]

#### The Enable Property

**What it controls:**
- [What happens when enable=true vs false]

**How enable is evaluated:**
```javascript
// [Code or explanation]
```

#### Visible + Enable Interactions

<!-- What happens when both are used together? -->

**Common scenarios:**
- Scenario 1: [Description and behavior]
- Scenario 2: [Description and behavior]

#### State Management Common Pitfalls

**Pitfall 1: [Name]**
- **Problem:** [What goes wrong]
- **Why it happens:** [Root cause]
- **Solution:** [How to fix]
- **Example:** [Real case]

**Pitfall 2: [Name]**
<!-- Add more pitfalls -->

#### Debugging State Issues

**Your debugging process:**
1. [Your step 1]
2. [Your step 2]

**What to check:**
- [ ] [Check 1]
- [ ] [Check 2]

**Common state bugs and fixes:**
- Bug: [Description] → Fix: [Solution]

---

### 3. Completion System

> **⚠️ CRITICAL:** One of the top 3 issues you handle

#### What Is Completion?

**Definition:**
<!-- In Runtime's context, what does "completion" mean? -->

**Business logic:**
<!-- When should a survey be "complete"? -->

**Technical implementation:**
<!-- How is completion actually tracked/determined? -->

#### Completion Logic Flow

```
[Diagram or step-by-step of how completion is determined]

Example:
User submits form
    ↓
Validation runs
    ↓
[Check 1]
    ↓
[Check 2]
    ↓
Completion flag set
    ↓
[What happens next?]
```

**Code location:** `[file path, specific function]`

#### Common Completion Issues

**Issue 1: Survey Not Marking Complete When It Should**

**Symptoms:**
- [What the user sees]
- [What shows in logs]

**Typical root causes:**
- Cause 1: [Explanation]
- Cause 2: [Explanation]

**How to debug:**
1. [Your step 1]
2. [Your step 2 - mention your shortcuts here]
3. [Your step 3]

**Common fixes:**
- Fix 1: [Description with code if applicable]
- Fix 2: [Description]

**Real example:**
<!-- Walk through a real case you solved -->
- **Date:** [When this happened]
- **Client/Survey:** [Which one]
- **Symptom:** [What was reported]
- **Investigation:** [What you did to find it]
- **Root cause:** [What you discovered]
- **Fix:** [What you changed] - Commit: [link]
- **Lesson learned:** [Key takeaway]

**Issue 2: Completion Firing Too Early**

**Symptoms:**
- [What happens]

**Typical root causes:**
- [Causes]

**How to debug:**
- [Your process]

**Common fixes:**
- [Solutions]

---

### 4. Matrix Component

> **⚠️ CRITICAL:** Complex component with unique behaviors

#### What Is Matrix?

**Description:**
<!-- What is the Matrix component? A table? Grid? -->

**Use cases:**
<!-- When do surveys use Matrix? -->

**Visual example:**
<!-- ASCII art or description of what it looks like -->
```
[Example of a matrix structure]
```

#### Matrix Structure

**Technical implementation:**
<!-- How is Matrix implemented in the code? -->

**Data model:**
```javascript
// How is matrix data stored?
{
  // [example structure]
}
```

#### Matrix + Expressions

> This seems to be a special case that's particularly complex

**Why Matrix expressions are different:**
- [Explanation]

**Special considerations:**
- [Point 1]
- [Point 2]

**Matrix expression examples:**
```javascript
// Example 1: [Description]
[code]

// Example 2: [Description]
[code]
```

#### Common Matrix Issues

**Issue 1: [Name]**
- **Symptom:** [What breaks]
- **Cause:** [Why]
- **Fix:** [How to resolve]

#### Debugging Matrix Problems

**Your approach:**
1. [Step 1]
2. [Step 2]

**Matrix-specific debugging tips:**
- [Tip 1]
- [Tip 2]

---

## Adding Features

> **Philosophy:** Think Static First, Then Dynamic

### Before You Start

**1. Understand the requirement fully**
- [ ] What should the feature do?
- [ ] Which surveys/clients need it?
- [ ] Any edge cases?
- [ ] Performance implications?

**2. Find similar existing features**
<!-- This is critical in a tightly coupled system -->

**Where to look:**
- [Location 1]: Look for [what]
- [Location 2]: Look for [what]

**Why this matters:**
- [Explain why finding existing patterns is important]
- [Example of when not doing this caused problems]

### The "As Simple As That" Guide

#### Step 1: [First Step]
<!-- Break down your actual workflow -->

**What to do:**
- [Action 1]
- [Action 2]

**Files to check:**
- `[file path]`: [Why]

**Example:**
<!-- Show a simple real example -->

#### Step 2: [Second Step]

**What to do:**
- [Action]

**Code pattern:**
```javascript
// Typical pattern for [what]
[code example]
```

#### Step 3: [Third Step]

<!-- Continue with all steps -->

### Best Practices for Adding Features

**✅ DO:**
- ✅ [Best practice 1 with explanation]
- ✅ [Best practice 2 with explanation]
- ✅ Follow existing patterns (even if you think your way is better - see Anti-Patterns below)
- ✅ Test with realistic data
- ✅ [More practices]

**❌ DON'T:**
- ❌ [Bad practice 1]
- ❌ [Bad practice 2]

### Testing Your Feature

**Test checklist:**
- [ ] [Test case 1]
- [ ] [Test case 2]
- [ ] Works in all supported browsers
- [ ] Performance is acceptable (define "acceptable")
- [ ] Doesn't break existing surveys

**How to test locally:**
```bash
[commands or process]
```

---

## Debugging & Tracing Bugs

> **Golden Rule:** If tracing takes over 2-3 hours, take a break. Most of the time, breaks work!

### Quick Reference Guides
We have several debugging shortcut guides for common scenarios:

1. [Completion Issues](runtime/debugging-shortcuts/completion.md)
   - When completion status isn't working
   - Multiple nested groups/records
   - Type mismatches in preloaded data

2. [Execute All Rules](runtime/debugging-shortcuts/execute-all-rules.md)
   - Finding problematic rules
   - UI visibility/enable issues
   - Quick steps to trace rule execution

3. [Expression Problems](runtime/debugging-shortcuts/expressions.md)
   - Expression syntax reference
   - Common patterns and examples
   - Where to set breakpoints

### Your Debugging Philosophy

<!-- Expand on why the 2-3 hour break rule works -->

**Why breaks work for Runtime specifically:**
- [Your insight from experience]
- [Pattern you've noticed]

**How to take an effective break:**
- [What you do during breaks]
- [How long to break for]

### Your Debugging Process

> **Golden Rule:** If tracing takes over 2-3 hours, take a break. Most of the time, breaks work!

#### Step 1: Reproduce the Issue

**Quick Checklist:**
1. Open the survey (readonly or edit)
2. Locate problematic element
3. Inspect element and copy ID
4. Identify element type (Control, Question, Group)

**Common Entry Points:**
- CallCenter: CallUnit or Revision
- Admin: Revision
- Tablet: Field Management building
- Landing Page: private survey

#### Step 2: Initial Diagnosis

**Key Functions to Check:**
- `objQuestioneer.ValidateRule`
- `_JSQuestioner.prototype.ExecuteAllRules`
- `_JSQuestioner.prototype.getCompletionStatus`
- `_JSQuestioner.prototype.ChangeValue`

**Questions to ask:**
- [ ] Is this expression-related?
- [ ] Is this state-related (visible/enable)?
- [ ] Is this completion-related?
- [ ] Is this Matrix-related?
- [ ] Is this a data issue?
- [ ] [Other categories]

**Quick checks:**
- [Check 1]: Look at [what]
- [Check 2]: Look at [what]

#### Step 3: Dive Deeper

<!-- Your actual debugging techniques -->

**Tools you use:**

**Browser DevTools:**
- [Specific Chrome/Firefox technique you use]
- [Breakpoint strategy]
- [Console commands you run]

**Logging:**
- How to add logs: [Your approach]
- Where logs appear: [Console? Files? Other?]
- Log patterns you look for: [Examples]

**Other tools:**
- [Any other debugging tools or techniques]

### Debugging Shortcuts Reference

For detailed debugging techniques, see:
- [Execute All Rules Guide](runtime/debugging-shortcuts/execute-all-rules.md)
- [Completion Debugging](runtime/debugging-shortcuts/completion.md)
- [Expression Debugging](runtime/debugging-shortcuts/expressions.md)

### Common Bug Categories & How to Trace Each

#### Category 1: Expression Bugs

**Typical symptoms:**
- [Symptom 1]
- [Symptom 2]

**Your tracing process for expressions:**
1. [Step 1]
2. [Step 2]

**Where to look:**
- Files: `[paths]`
- Functions: `[names]`

**Case study:**
<!-- Real example of an expression bug you traced -->

#### Category 2: State Bugs (Visible/Enable)

**Typical symptoms:**
- [Symptom]

**Your tracing process:**
1. [Step]

**Case study:**
<!-- Real example -->

#### Category 3: Completion Bugs

<!-- Reference the completion section above, but add tracing-specific info -->

**Your shortcuts for completion issues:**
- [Shortcut 1]
- [Shortcut 2]

#### Category 4: Matrix Bugs

**Special considerations for Matrix:**
- [Point 1]

**Your approach:**
1. [Step]

#### Category 5: Performance Issues

**How to identify:**
- [Indicators]

**Profiling:**
- [How you profile Runtime]

**Common culprits:**
- [Cause 1]
- [Cause 2]

### Debugging Case Studies

> Real examples that show your debugging process in action

#### Case Study 1: [Bug Title]

**Date:** [When]  
**Time to solve:** [How long]  
**Client/Survey:** [Which]

**The Bug:**
- Reported issue: [What was reported]
- Actual problem: [What it really was]

**Investigation:**
1. [What you tried first]
2. [What you tried second]
3. [The breakthrough moment]

**Root Cause:**
[Deep explanation]

**The Fix:**
```javascript
// Before
[old code]

// After
[new code]
```

**Commit:** [link if available]

**Lessons Learned:**
- [Key takeaway 1]
- [Key takeaway 2]

**Similar bugs to watch for:**
- [Related issue pattern]

---

## How To

- [Add Feature](runtime/how-to/add-feature.md) — Practical "As Simple As That" guide for adding features
- [Custom Development](runtime/how-to/custom-development.md) — Patterns and rules for custom development
- [Fix Bugs](runtime/how-to/fix-bugs.md) — Bug triage and fix process


<!-- Add 3-5 more diverse case studies -->

---

## Common Issues & Solutions

> Quick reference for frequent problems

See [`reference/recurring-issues.md`](reference/recurring-issues.md) for detailed solutions to:
- Upload Sample issues
- Email sending problems
- Survey submission not saving
- Other common problems

### Release Process References
- [Company Release Process](release-management/company-release.md)
- [Client Release Process](release-management/client-release.md) (using NPC as example)

### Tools & Resources
See [`reference/tools-I-use.md`](reference/tools-I-use.md) for:
- Diagram tools (Mermaid, PlantUML)
- Documentation tools
- Database visualization
- JSON comparison tools

### Contact Information
See [`reference/contacts.md`](reference/contacts.md) for the complete team directory including:
- Core technical team
- Database experts
- DevOps team
- Project-specific support contacts

### Issue 1: [Name]

**Frequency:** [How often does this happen?]

**Symptoms:**
- User sees: [What]
- Logs show: [What]

**Root Cause:**
[Explanation]

**Quick Fix:**
```javascript
// or bash commands, or steps
[the quick fix]
```

**Proper Fix:**
[If different from quick fix]

**Why we haven't fixed it properly:**
[Context - technical debt? Business priorities?]

**Related commits/PRs:**
- [Links]

### Issue 2: [Name]
<!-- Repeat for all common issues -->

---

## Anti-Patterns (What NOT to Do)

> **⚠️ CRITICAL:** These will save the next developer weeks of pain

### Anti-Pattern 1: Don't Put AI-Generated Code In Bluntly

**Why this is a problem:**
- [Specific reason 1]
- [Specific reason 2]

**Real example of what went wrong:**
<!-- Tell the story -->
- What was asked: [Goal]
- What AI suggested: [The code]
- What broke: [The problem]
- Why it broke: [Root cause]
- Time wasted: [How long to fix]

**The right approach:**
1. [Your step 1]
2. [Your step 2]

**When AI can help:**
- [Scenario where AI is useful]

**When to avoid AI:**
- [Scenarios to avoid]

---

### Anti-Pattern 2: Don't Reinvent Existing Patterns

**The problem:**
> "Don't do anything new that exists in a different way just because your logic is better. You add more layers to debug for next developers or yourself perhaps."

**Why this matters in Runtime:**
<!-- Expand on this wisdom -->
- [Explanation of the tight coupling problem]
- [How new patterns complicate debugging]

**Real example:**
- What someone wanted to do: [Goal]
- Why their approach seemed better: [Logic]
- What went wrong: [Problem]
- How it added debug layers: [Explanation]

**How to find existing patterns:**
1. [Where to look]
2. [How to search codebase]
3. [Who to ask (Jamil!)]

**When it IS okay to create new patterns:**
- [Legitimate scenario 1]
- [Legitimate scenario 2]

**Code example:**
```javascript
// ❌ DON'T: Create a new way to do X
[example of bad approach]

// ✅ DO: Use existing pattern for X
[example of correct approach]
```

---

### Anti-Pattern 3: Think Static First, Then Dynamic

**What this means:**
<!-- This is a great principle - expand it! -->

**The philosophy:**
[Explain your thinking here]

**Why static-first works better in Runtime:**
- [Reason 1]
- [Reason 2]

**The process:**

**Step 1: Static solution**
```javascript
// First, solve it the simple/static way
[example code]
```

**Step 2: Evaluate if dynamic is needed**
- Ask: [Question 1]
- Ask: [Question 2]

**Step 3: If dynamic is needed, build on static**
```javascript
// Then add dynamic layer on top of proven static solution
[example code]
```

**Real example:**
- **Requirement:** [What was needed]
- **Static approach:** [How you solved it statically first]
- **Why static worked / didn't work:** [Analysis]
- **Dynamic approach (if needed):** [How you made it dynamic]

**Common mistakes:**
- ❌ [Mistake 1]: Leads to [problem]
- ❌ [Mistake 2]: Leads to [problem]

---

### Anti-Pattern 4: [Add More If You Have Them]

<!-- Any other common mistakes you've seen or made? -->

---

## Known Bugs & Limitations

> Current issues that aren't fixed yet

### Critical Bugs

#### Bug 1: [Title]
- **Severity:** [Critical/High/Medium/Low]
- **Affects:** [Which clients/surveys]
- **Symptom:** [What happens]
- **Workaround:** [Current temporary fix]
- **Why not fixed:** [Reason - complexity? priority? risk?]
- **Tracked in:** [Ticket number/link if applicable]

### Minor Bugs

#### Bug 1: [Title]
<!-- Same structure -->

### Known Limitations

#### Limitation 1: [Title]
- **What:** [Description]
- **Impact:** [Who/what it affects]
- **Workaround:** [If any]
- **Future plans:** [Will this be addressed?]

---

## Reference

### File Structure
```
/runtime
  /src
    /core
      - runtime.js          [Description of what this file does]
      - expressions.js      [The expression engine]
      - state.js            [State management]
      - completion.js       [Completion logic]
    /components
      - matrix.js           [Matrix component]
      - [other-component].js
    /templates
      - [templates]
    /lib
      - [libraries]
  /dist
    - [built files]
  /tests
    - [test files]
```

### Key Files Deep Dive

#### File: `core/runtime.js`
- **Purpose:** [Main purpose]
- **Size:** [Approximate line count]
- **Key functions:**
  - `init()`: [What it does, when it's called]
  - `[function2]()`: [Description]
- **Touches this when:** [Scenarios]
- **Dependencies:** [What it depends on]
- **Critical notes:** [Any gotchas]

#### File: `core/expressions.js`
- **Purpose:** Expression parsing and evaluation
- **Key functions:**
  - `parseExpression(str)`: [Details]
  - `evaluateExpression(expr, context)`: [Details]
- **Notes:** [Important things to know]

<!-- Add more key files -->

### Important Functions Reference

#### Function: `evaluateExpression(expr, context)`
- **Location:** `core/expressions.js` line [X]
- **Purpose:** [What it does]
- **Parameters:**
  - `expr`: [Description]
  - `context`: [Description]
- **Returns:** [What]
- **Side effects:** [Any]
- **Called by:** [Where/when]
- **Gotchas:** [Issues to watch for]

<!-- Add more critical functions -->

### jQuery Patterns Used

> For the team that's used to Angular/Node

**Pattern 1: Event Delegation**
```javascript
// How Runtime uses jQuery event delegation
[example]

// Why it's done this way: [Explanation]
```

**Pattern 2: [Other Pattern]**
<!-- Document jQuery-specific patterns the team should know -->

### EJS Template Patterns

**Pattern 1: [Name]**
```ejs
<%# Example EJS pattern %>
[code]
```
- **Where used:** [Files]
- **Variables available:** [List]

### Common Error Messages

| Error Message | Meaning | Usual Cause | Fix |
|--------------|---------|-------------|-----|
| "[Error 1]" | [What it means] | [Why it happens] | [How to fix] |
| "[Error 2]" | [What it means] | [Why it happens] | [How to fix] |

### Performance Benchmarks

<!-- If you have any performance expectations/benchmarks -->

**Acceptable performance:**
- Survey load time: [X]ms
- Expression evaluation: [X]ms
- [Other metrics]

**When performance is a problem:**
- [Indicator 1]
- [Indicator 2]

---

## Appendix

### Glossary

- **Term 1:** [Definition]
- **Completion:** [Your specific definition in Runtime context]
- **Expression:** [Definition]
- **Matrix:** [Definition]

### Helpful Resources

- Internal Wiki: [Link]
- Original documentation: [Link if exists]
- Jamil's notes: [Link if exists]
- [Other resources]

### Contact for Runtime Questions

**Core Team**
- **Jamil**
  - Primary expert for AL-Khawarizmi
  - Go-to person for any system questions
  - Best overall knowledge and experience

- **Database Experts**
  - **Rasha**: Primary database expert
  - **Saleh**: Secondary DB expert, Qatar/Iraq focus

- **Development Team**
  - **Hamza Ayyad**: Full-stack developer
  - **Ziad**: UI/Design lead
  - **Ahmad Sadieh**: AI features specialist
  - **Mohammad AlJezawi**: Flutter apps expert and a solid Backend Developer

**DevOps Team**
- **Ahmad Naser & Mustafa Alyousef**
  - Handle deployments and server infrastructure
  - Contact for environment issues

**Project Support**
- NPC: Abdallah Mudghamash
- RAK: Noor
- SHJ: Adham
- Economic Survey: Bushra
- DOS: Abd-Alarahman Alabed
- IRAQ: Mohammad Alhasan
- KSA: Mais


**My Message**  
