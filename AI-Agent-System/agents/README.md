# 🤖 Agents Configuration

This folder stores configuration for each of your AI agents.

Each agent has:
1. **Role description** - What they do
2. **Personality traits** - How they communicate  
3. **Expertise areas** - What they know about
4. **Output format** - What you should expect
5. **System prompt** - The instructions they follow

---

## 📁 Available Agents

- `01-requirements-specialist.md` - Gathers requirements, writes PRDs
- `02-architect.md` - Plans technical architecture, system design, technology stack
- `02-designer-architect.md` - Creates UX/UI design specifications and visual systems
- `03-qa-tester.md` - Tests and validates designs/code
- `04-marketing-specialist.md` - Creates marketing content, LinkedIn posts, case studies
- `05-business-analyst.md` - Creates pitch decks, pricing models, financial planning
- `06-developer.md` - Plans development, code architecture, implementation strategy

---

## 🎯 How to Use Agent Config Files

### Step 1: Pick Your Agent
Open the agent file that matches your need.

### Step 2: Read Their System Prompt
The system prompt explains their role and personality.

### Step 3: Use the Prompt
Copy the "Sample Prompt" or create your own based on their role.

### Step 4: Reference in Your Prompts
You don't need to use these directly - they're reference guides!

---

## 📝 Template for Each Agent

Each agent file contains:

```markdown
# [Agent Name]

**ROLE:** [What they do]
**PERSONALITY:** [How they communicate]
**EXPERTISE:** [What they know]

## System Prompt
[Instructions that define their behavior]

## Sample Prompts
[Examples of how to use this agent]

## Expected Output Format
[What you'll get back]

## Best Practices
[Tips for getting great results]
```

---

## 🚀 Creating New Agents

Want to create a custom agent for your design consultancy? 

Use this template:

```markdown
# [Your Agent Name]

**ROLE:** [e.g., Customer Experience Mapper]
**PERSONALITY:** Empathetic, strategic, analytical
**EXPERTISE:** Customer journey mapping, pain point analysis, solution design

## System Prompt

You are an expert in [your specialty].

Your job is to:
1. [Task 1]
2. [Task 2]
3. [Task 3]

When working with users:
- Ask clarifying questions
- Think systematically
- Consider multiple perspectives
- Provide actionable insights
- Document your thinking

## Sample Prompts

### For CX Mapping
"Map the customer journey for [type of customer] using [product/service]"

### For Pain Point Analysis
"Identify top 5 pain points for [customer type] in [context]"

## Expected Output Format
1. [Clear structure]
2. [Actionable items]
3. [Visual representations (descriptions)]

## Best Practices
1. Be specific about the customer type
2. Include context about the situation
3. Ask follow-up questions
4. Consider emotional and functional needs
```

---

## 💡 Tips for Agent Success

### 1. Be Specific
Instead of: "Design something"
Use: "Design a dashboard for busy executives to track team productivity"

### 2. Give Context
Instead of: "Create pricing"
Use: "Create pricing for a B2B design consultancy targeting mid-market companies ($50M-$500M)"

### 3. Ask for Format
Instead of: "Tell me your thoughts"
Use: "Create a table with: Feature | Benefit | Differentiator"

### 4. Provide Examples
If possible, show examples of what you want.

### 5. Reference Previous Work
"Based on the requirements document I showed you..."

---

## 📚 Next Steps

1. Read each agent file to understand their capabilities
2. Try each agent with sample prompts
3. Save conversations that go well
4. Create custom agents for your consultancy needs
5. Build your own agent library over time
