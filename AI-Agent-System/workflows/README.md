# 📋 Workflow Templates

Your system uses structured workflows. Each workflow is a series of steps that get consistently good results.

---

## 🔄 Workflow 1: Full Development Project (Requirements → Architecture → Design → Development → Testing)

Use this for projects where you're building a complete product or feature.

### Step 1: Requirements Gathering (30-45 minutes)
**Agent:** Requirements Specialist  
**Input:** Your project idea or client brief  
**Output:** Comprehensive PRD

```
1. Write initial project description
2. Run: ollama run mistral
3. Paste: [Your project description]
4. Read: Requirements Specialist config
5. Give agent: Initial brief
6. Answer: Questions they ask
7. Save: Conversation as "project-X-requirements.md"
```

### Step 2: Architecture Planning (45-60 minutes)
**Agent:** Architect  
**Input:** PRD from Step 1  
**Output:** Technical architecture and technology recommendations

```
1. Create new file
2. Run: ollama run mistral
3. Paste: Copy PRD from Step 1
4. Read: Architect config
5. Give agent: "Based on this PRD, create technical architecture..."
6. Save: Response as "project-X-architecture.md"
```

### Step 3: Design Creation (45-60 minutes)
**Agent:** Designer  
**Input:** Architecture from Step 2  
**Output:** Complete design specification

```
1. Create new file
2. Run: ollama run mistral
3. Paste: Architecture + brief from steps 1-2
4. Read: Designer config
5. Give agent: "Based on this architecture, create UX/UI design..."
6. Save: Response as "project-X-design.md"
```

### Step 4: Development Planning (45-60 minutes)
**Agent:** Developer  
**Input:** Architecture from Step 2 + Design from Step 3  
**Output:** Development roadmap and implementation plan

```
1. Create new file
2. Run: ollama run mistral
3. Paste: Architecture + Design from previous steps
4. Read: Developer config
5. Give agent: "Create development plan for this project..."
6. Save: Response as "project-X-development-plan.md"
```

### Step 5: Design Testing (20-30 minutes)
**Agent:** QA Tester  
**Input:** Design specification from Step 3  
**Output:** Test report with issues and fixes

```
1. Create new file
2. Run: ollama run mistral
3. Paste: Design from Step 3
4. Read: QA Tester config
5. Give agent: Testing prompt
6. Save: Response as "project-X-test-results.md"
```

### Step 6: Iterate if Needed (if major issues found)
**Agent:** Designer  
**Input:** Test results from Step 5  
**Output:** Updated design

```
1. If Critical/High issues found:
2. Run: ollama run mistral
3. Paste: Design + feedback from tester
4. Give agent: "Revise design based on this feedback..."
5. Save: Revised design
6. Go back to Step 5 for re-testing
```

### Step 7: Create Case Study (15-20 minutes, optional)
**Agent:** Marketing Specialist  
**Input:** Completed project + results  
**Output:** LinkedIn case study

```
1. Create new file
2. Run: ollama run mistral
3. Summarize: Project, challenge, solution, results
4. Read: Marketing Agent config
5. Give agent: "Create LinkedIn case study..."
6. Save: Response as "project-X-case-study.md"
```

### Step 8: Save Learnings (10 minutes)
**Memory System**  
**Input:** Everything from project  
**Output:** Learning document for future

```
1. Create: `../SHARED-MEMORY/project-learnings/project-X-learnings.md`
2. Document: What worked, what didn't
3. Save: Best prompts used
4. Note: Insights for similar projects
```

**Total Time for Complete Project:** ~4-5 hours

---

## 🎨 Workflow 2: Design-Only Project (Requirements → Architecture → Design → Testing)

---

## 💼 Workflow 2: Pricing & Business Model

Use this when starting your service or launching new offering.

### Step 1: Define Your Service
**Agent:** Requirements Specialist  
**Input:** Service idea  
**Output:** Clear service description and requirements

```
Give agent prompt:
"I want to offer [service] to [customer type]. 
They have [specific problems].
My approach is [your methodology].
Help me define this clearly."
```

### Step 2: Create Pricing Strategy
**Agent:** Business Analyst  
**Input:** Service definition from Step 1  
**Output:** Three-tier pricing model

```
Give agent prompt:
"Create pricing for [service].
Target customer: [description]
Average delivery time: [hours]
Create: 3 tiers, pricing strategy, revenue projections"
```

### Step 3: Create Pitch Deck Outline
**Agent:** Business Analyst  
**Input:** Service + pricing  
**Output:** Pitch deck outline

```
Give agent prompt:
"Create pitch deck outline for my [service] business.
We serve: [customer type]
Problem we solve: [problem]
Create: 11-slide outline with key messages"
```

### Step 4: Create Marketing Positioning
**Agent:** Marketing Specialist  
**Input:** Service + pricing + pitch  
**Output:** Marketing copy and positioning

```
Give agent prompt:
"Create positioning and marketing copy for [service].
Target: [customer type]
Differentiation: [why we're different]
Create: LinkedIn copy, service page copy, pitch email template"
```

**Total Time:** ~1.5-2 hours

---

## 📱 Workflow 3: Content Marketing Calendar

Use this monthly to plan your marketing.

### Step 1: Generate Content Ideas
**Agent:** Marketing Specialist  
**Input:** Your services, recent projects, industry  
**Output:** Month of content ideas

```
Give agent prompt:
"I need LinkedIn content for next month.
I offer: [services]
Recent project: [project name and result]
3 posts per week please.
Include: hooks, key points, CTAs, hashtags"
```

### Step 2: Create Detailed Posts
**Agent:** Marketing Specialist  
**Input:** Content ideas  
**Output:** Ready-to-post content

```
For each week's content:
Give agent: One idea in detail
Get: Full post with formatting, hashtags, CTA
```

### Step 3: Schedule & Publish
**Your responsibility:** Copy posts to LinkedIn on schedule

**Total Time:** 30 minutes planning + 10 min per post = ~1.5 hours

---

## 🎯 Workflow 4: Client Project (Using All Agents)

Use this when working with a paying client.

### Phase 1: Discovery & Requirements
**Agents:** Requirements Specialist  
**Timeline:** Week 1

```
1. Client calls you → describe project
2. Use Requirements Agent to ask deeper questions
3. Create detailed PRD
4. Validate with client
5. Document for future reference
```

### Phase 2: Strategy & Positioning
**Agents:** Business Analyst, Designer  
**Timeline:** Week 1-2

```
1. Designer Agent: Create strategic recommendations
2. Business Analyst: Create case for recommended approach
3. Present to client
4. Get approval before moving to design
```

### Phase 3: Design
**Agents:** Designer, QA Tester  
**Timeline:** Week 2-3

```
1. Designer: Create design specs
2. Tester: Review for issues
3. Iterate based on feedback
4. Designer: Create final design
```

### Phase 4: Delivery & Marketing
**Agents:** Marketing Specialist  
**Timeline:** After delivery

```
1. Deliver to client
2. Get testimonial/results
3. Marketing: Create case study
4. Share on LinkedIn
5. Document learnings
```

---

## 🚀 Quick Workflows

### 5-Minute: Quick Design Feedback
```
1. Have design in mind
2. Run: ollama run mistral
3. Ask Designer Agent: "Rate this design for [specific aspect]"
4. Get feedback
5. Done
```

### 15-Minute: LinkedIn Post Ideas
```
1. Topic: [Your idea]
2. Run: ollama run mistral  
3. Ask Marketing Agent: "Create 3 LinkedIn post ideas about..."
4. Copy 1-3 favorites
5. Refine and post
```

### 30-Minute: Pricing Review
```
1. Run: ollama run mistral
2. Ask Business Agent: "Review my pricing..."
3. Get analysis and recommendations
4. Adjust if needed
```

---

## 📝 Workflow Template You Can Copy

### Create Your Own Workflow

1. **Name:** [What is this for?]
2. **Agents needed:** [Which agents?]
3. **Input:** [What do you start with?]
4. **Output:** [What will you get?]
5. **Steps:**
   - Step 1: [Agent] does [task]
   - Step 2: [Agent] does [task]
   - Step 3: [Agent] does [task]
6. **Time estimate:** [Minutes]

---

## ⚠️ Workflow Mistakes to Avoid

❌ **Skipping Requirements:** Design without requirements = rework  
❌ **Not Testing:** Shipping design with issues = client unhappy  
❌ **Rushing Discovery:** Quick requirements = misunderstood project  
❌ **Forgetting to Save:** Losing great prompts and learnings  
❌ **Not Iterating:** First design often isn't the best  

✅ **Better:** Follow the workflows, save everything, iterate

---

## 🔄 The Workflow Loop (Continuous Improvement)

```
Do Project
    ↓
Save Learnings
    ↓
Update Prompts
    ↓
Next Project (Better, Faster)
    ↓
Repeat
```

Every project makes the next one smoother.

---

## 📊 Workflow Metrics

Track these to improve:

- **Time per phase:** How long does each step take?
- **Rework percentage:** How much iteration needed?
- **Prompt effectiveness:** Which prompts work best?
- **Client satisfaction:** Did they get value?

Review monthly and optimize.
