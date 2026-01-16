# Neuro-SAN Agent Specification

## 📖 Overview
This document defines the standard specification for creating AI agents on the Neuro-SAN platform.  
Each agent must follow this structure to ensure compatibility, stability, and scalability.

---

## 🎯 Agent Purpose

**Agent Name:** {AGENT_NAME}  
**Description:** {WHAT_THIS_AGENT_DOES}  
**Target Users:** {WHO_WILL_USE_IT}  
**Inputs:** {USER_INPUTS}  
**Outputs:** {AGENT_OUTPUTS}  

---

## 🏗️ Architecture

**Flow:**
User → Front Man Agent (LLM) → Coded Tools → Final Output

**Rules:**
- First tool MUST be an LLM agent  
- Coded tools handle logic/API calls  
- All outputs are text  
- Errors are handled gracefully  

---

## 📂 File Structure

coded_tools/{agent_name}/
├── tools.py
└── init.py

registries/basic/
└── {agent_name}.hocon

yaml
Copy code

---

## 🧩 Components

### 1. HOCON File
- Metadata (description, tags, sample queries)
- LLM Front Man agent
- Tool definitions
- Tool relationships
- Instructions

### 2. Tools File (tools.py)
- Inherits from BaseTool
- Contains API logic / processing logic
- Handles errors
- Uses logging

### 3. Init File
- Exports tool classes

---

## 🛠️ Tool Standards

All tools must:

- Inherit from `BaseTool`
- Define `name` and `description`
- Implement `run()`
- Match HOCON parameters
- Return strings only
- Log actions
- Catch exceptions

---

## 🧠 LLM Instructions Standard

Instructions must:
- Define agent behavior
- Specify tool usage
- Describe output format
- Define tone
- Avoid ambiguity

---

## 🔑 Environment Variables

Example:
```bash
OPENAI_API_KEY=your-key
🧪 Testing Requirements
Agent appears in UI

Sample queries work

No errors in logs

Tools execute correctly

🚀 Deployment Checklist
Files named correctly

HOCON syntax valid

Tools imported in init.py

API keys set

Logging enabled

📈 Success Criteria
Agent responds correctly

Handles errors

Outputs structured results

Works across multiple inputs

🎓 Learning Goals
Understand HOCON

Build tools

Design workflows

Debug agents

Optimize performance

scss
Copy code

---

# 📄 TODO.md  
*(Universal Agent Creation Checklist)*

```md
# AI Agent Creation TODO

## 1. Define Purpose
- [ ] Agent name
- [ ] Description
- [ ] Target users
- [ ] Inputs
- [ ] Outputs

## 2. Design Architecture
- [ ] Front Man agent
- [ ] Tool list
- [ ] Workflow

## 3. Create Files
- [ ] tools.py
- [ ] __init__.py
- [ ] agent_name.hocon

## 4. Configure HOCON
- [ ] Metadata added
- [ ] Sample queries
- [ ] Instructions written
- [ ] Tools linked
- [ ] Front Man first

## 5. Implement Tools
- [ ] BaseTool inheritance
- [ ] name & description
- [ ] run() method
- [ ] Error handling
- [ ] Logging

## 6. Environment Setup
- [ ] Install dependencies
- [ ] Set API keys
- [ ] Test APIs

## 7. Testing
- [ ] Agent appears in UI
- [ ] Sample queries work
- [ ] No console errors

## 8. Optimization
- [ ] Clean responses
- [ ] Fast execution
- [ ] Clear formatting

## 9. Documentation
- [ ] Update README (optional)
- [ ] Comment code

## 10. Final Check
- [ ] No TODOs left
- [ ] No hardcoded keys
- [ ] Production ready