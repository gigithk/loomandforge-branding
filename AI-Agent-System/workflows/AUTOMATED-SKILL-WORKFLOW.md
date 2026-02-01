# 🤖 Automated Skill Workflow Guide

How to set up your Designer Agent to automatically call skills when needed.

---

## What We've Built

### 1. ✅ Skills Registry
**File:** `/config/skills-registry.md`
- Maps all 13 available skills to agents
- Shows skill dependencies and sequences
- Quick reference matrix

### 2. ✅ Designer Agent with Skill Recognition
**File:** `/agents/02-designer-architect.md`
- Designer knows about 6 key skills
- Automatically mentions which skill to execute
- Follows proper skill sequence
- Says "NEXT SKILL NEEDED:" to trigger execution

### 3. ✅ Custom Design Inspiration Research Skill
**Folder:** `/skills/skills/design-inspiration-research/`
- Complete skill for website research
- Structured analysis framework
- Generates 3 creative directions
- Design language documentation
- References and analysis scripts

### 4. ✅ Creative Design Workflow
**File:** `/workflows/CREATIVE-DESIGN-WORKFLOW.md`
- 8-phase design workflow
- Includes inspiration research
- Multiple design directions
- Complete timeline

---

## Current State: Manual Workflow

Right now, the workflow is **semi-automated**:

```
Designer Agent says:
"NEXT SKILL NEEDED: design-inspiration-research"

You manually:
1. Open design-inspiration-research/SKILL.md
2. Follow the research process
3. Copy output back to Designer
4. Designer continues with next skill
```

This works great and is fully functional! But let's understand the automation levels.

---

## Three Levels of Automation

### Level 1: Manual (Current - Fully Functional ✅)

**How it works:**
```
User → Designer Agent → "NEXT SKILL: X" → User runs skill → Designer continues
```

**Pros:**
- Works now with Ollama
- Full user control
- Understand what skills do
- No additional setup needed

**Cons:**
- Requires manual copying
- User must run each skill
- Takes more time
- More steps

**When to use:** Now (to learn the system)

---

### Level 2: Semi-Automated (With Crew.AI - Future)

**How it works:**
```
Designer Agent → Crew Agent → Skill A → Skill B → Skill C → Designer continues
```

**Pros:**
- More seamless workflow
- Less manual copying
- Agents orchestrate

**Cons:**
- Requires Crew.AI setup
- Requires Python understanding
- More complex configuration

**When to use:** After mastering Level 1

---

### Level 3: Fully Automated (With MCP - Advanced Future)

**How it works:**
```
Designer Agent (calls skill as function) → Skill executes → Output fed back automatically
```

**Pros:**
- Completely seamless
- Agents directly invoke skills
- Professional workflow
- Future-proof

**Cons:**
- Requires MCP server setup
- Most complex
- Requires advanced knowledge

**When to use:** When scaling team

---

## Current Workflow: Manual (Level 1)

This is what you use **right now**. It's fully functional and recommended to learn with.

### Designer Agent Flow:

**1. You give Designer a brief:**
```
Execute: design-inspiration-research skill

Websites I love:
1. Stripe.com
2. Nike.com
3. Dribbble.com

Project: Mobile fitness app
```

**2. Designer analyzes and says:**
```
✓ I'll help design your fitness app

NEXT SKILL NEEDED: design-inspiration-research
INPUT: [Website URLs and analysis framework]
REASON: Need to research inspiration and generate creative directions

Once you execute this skill:
- Analyze the 3 websites
- Extract design principles
- Generate 3 creative directions
- Provide recommendations

Then return the output and I'll create detailed wireframes.
```

**3. You manually execute skill:**
- Open `/skills/skills/design-inspiration-research/SKILL.md`
- Use the research process
- Document findings
- Generate 3 directions

**4. You provide skill output to Designer:**
```
Here's the design inspiration research output:

DIRECTION A: Bold Modern
[Detailed specifications]

DIRECTION B: Playful Creative  
[Detailed specifications]

DIRECTION C: Minimal Professional
[Detailed specifications]

RECOMMENDATION: Direction B
```

**5. Designer continues:**
```
Excellent! Direction B is perfect for engagement.

NEXT SKILL NEEDED: canvas-design
INPUT: [Design language from Direction B]
REASON: Create detailed wireframes and specifications

This will generate:
- Wireframes
- Component specs
- Layout details
- Typography details
```

**6. Repeat for each skill**

---

## How Skills Fit into Designer Agent

### Skill Sequence for Full Design Project:

```
┌─────────────────────────────────────────────────────┐
│ START: Design Project Brief                          │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ SKILL 1: brand-guidelines                            │
│ Purpose: Establish brand foundation                  │
│ Output: Brand personality, colors, typography       │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ SKILL 2: design-inspiration-research                │
│ Purpose: Research websites, generate directions     │
│ Output: 3 creative directions + recommendation      │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ SKILL 3: canvas-design                              │
│ Purpose: Create wireframes and specs                │
│ Output: Detailed design specifications              │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ SKILL 4: theme-factory (optional)                   │
│ Purpose: Generate color system                      │
│ Output: Color palette + design tokens               │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ SKILL 5: frontend-design (optional)                 │
│ Purpose: Design UI components                       │
│ Output: Component library + specs                   │
└────────────────┬────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│ END: Complete Design System Ready                    │
└─────────────────────────────────────────────────────┘
```

---

## Using Your System: Step-by-Step

### Project: Design a Fitness App

**Step 1: Prepare**
- Open Ollama with Mistral model: `ollama run mistral`
- Open VS Code with your workspace
- Have Designer Agent prompt ready

**Step 2: Designer Phase**
```
# Open Terminal in VS Code, run:
ollama run mistral

PROMPT:
You are Designer Agent [copy from /agents/02-designer-architect.md]

Design Brief:
[Your fitness app brief]
```

**Step 3: Designer Recommends Skill**
Designer outputs:
```
"NEXT SKILL NEEDED: design-inspiration-research"
```

**Step 4: Execute Skill**
```
# Read the skill:
cat /Users/hanna/Documents/My\ Projects/Project\ setup/skills/skills/design-inspiration-research/SKILL.md

# Use the research framework to analyze your websites
# Document findings in a file
```

**Step 5: Feed Output Back**
```
Paste the research findings back to Designer Agent

Designer outputs next skill recommendation
```

**Step 6: Repeat for Each Skill**
Continue this cycle for canvas-design, theme-factory, etc.

---

## Saving Your Work

After each phase, save to shared memory:

```
../SHARED-MEMORY/conversations/
  /design-project-name-date.md

Structure:
- Project name
- Design brief
- Skills executed
- Key decisions
- Design output
- Learnings
```

---

## What Happens Next (Roadmap)

### Phase 1: Now ✅
- Manual workflow with skills
- Learn how each skill works
- Build design using manual flow
- Document learnings

### Phase 2: Next (Month 2-3)
- Optional: Set up Crew.AI if you want automation
- Create more custom skills as needed
- Advanced skill orchestration

### Phase 3: Advanced (Month 3-6)
- Optional: MCP integration for full automation
- Scale to team workflow
- Advanced agent collaboration

---

## Key Points

1. **This System Works Now** - No additional tools needed
2. **You're in Control** - See exactly what each skill does
3. **Learning Opportunity** - Understand design workflow deeply
4. **Foundation for Growth** - Easy to upgrade to Crew.AI later
5. **Skills Are Extensible** - Create more custom skills as needed

---

## Quick Start: First Project

### Timeline: 3-4 hours

1. **Research Phase (30-45 min)**
   - Use `design-inspiration-research` skill
   - Analyze 3-5 websites
   - Generate 3 directions

2. **Design Phase (1-1.5 hours)**
   - Use `canvas-design` skill
   - Create wireframes
   - Write specs

3. **Refinement Phase (30-45 min)**
   - Use `theme-factory` skill (if needed)
   - Finalize colors
   - Complete component library

4. **Validation Phase (20-30 min)**
   - Use QA Tester Agent
   - Validate design quality
   - Check accessibility

5. **Documentation (20 min)**
   - Save to memory
   - Document learnings
   - Save best prompts to library

---

## Start Here

✅ You now have:
- 13 available skills organized
- Designer Agent configured with skill references
- Custom design-inspiration-research skill created
- Creative design workflow documented
- Semi-automated workflow ready

**Next action:** Create your first design project using this workflow!

### Try It:

```bash
# 1. Start Ollama
ollama run mistral

# 2. Copy Designer system prompt into Terminal

# 3. Give design brief

# 4. When Designer says "NEXT SKILL NEEDED"
   Open the skill file and execute it manually

# 5. Feed output back to Designer

# 6. Continue until design is complete
```

**You're ready to go!** 🚀
