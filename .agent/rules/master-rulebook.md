---
trigger: always_on
---

# Neuro-SAN Agent Rulebook

## 🔒 Core Rules

1. First tool must be an LLM agent  
2. Coded tools cannot be front man  
3. Tool names must match everywhere  
4. HOCON syntax must be valid  
5. Always include metadata  
6. Always include sample queries  
7. Tools must inherit BaseTool  
8. Tools must return strings  
9. Errors must be handled  
10. Logging is mandatory  

---

## 📁 File Rules

- Folder name = agent name  
- tools.py is required  
- __init__.py is required  
- HOCON name must match folder  

---

## 🧠 LLM Instruction Rules

- Must explain behavior  
- Must explain tool usage  
- Must define output format  
- Must guide decision flow  

---

## 🛠️ Tool Rules

Each tool must:
- Have a unique name  
- Have a description  
- Use run()  
- Catch exceptions  
- Log activity  

---

## 🚫 Forbidden

- No hardcoded API keys  
- No missing files  
- No silent failures  
- No unclear instructions  
- No browser storage usage  

---

## ✅ Required

- Clean outputs  
- Clear formatting  
- Structured responses  
- Reliable execution  

---

## 🧪 Testing Rules

Before using:
- No errors in logs  
- Agent visible in UI  
- Sample queries pass  

---

## 🏁 Final Rule

**If the agent is not fully functional, it is not complete.**
