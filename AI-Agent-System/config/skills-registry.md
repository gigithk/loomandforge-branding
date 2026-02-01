# 🎯 Skills Registry & Agent-Skill Mapping

This registry maps your available skills to agents and defines when/how to use them.

---

## 📚 Available Skills in Your Workspace

### Core Design Skills

#### 1. **brand-guidelines** - Brand Identity & Voice
- **Purpose:** Ensure consistent brand expression across all designs
- **When to use:** Every design project needs brand consistency
- **Agents that use it:** Designer, Marketing, Business
- **Output:** Brand guidelines, color palette, typography rules, voice guide
- **Next skill:** Use after brand-guidelines → canvas-design

#### 2. **canvas-design** - Design Specifications & Wireframes
- **Purpose:** Create detailed design specs, wireframes, and visual layouts
- **When to use:** After brand-guidelines, when creating actual designs
- **Agents that use it:** Designer (PRIMARY), Developer
- **Output:** Wireframes, design specifications, component layouts
- **Next skill:** Use after canvas-design → web-artifacts-builder

#### 3. **theme-factory** - Color & Design Systems
- **Purpose:** Generate cohesive color palettes and design themes
- **When to use:** Need custom color systems or theme variations
- **Agents that use it:** Designer, Frontend Designer
- **Output:** Color palettes, theme variations, design tokens
- **Prerequisites:** Use after brand-guidelines

#### 4. **frontend-design** - UI Patterns & Components
- **Purpose:** Design modern UI components and patterns
- **When to use:** Designing interface components and patterns
- **Agents that use it:** Designer, Developer
- **Output:** Component designs, UI patterns, interaction specs
- **Complements:** canvas-design

#### 5. **web-artifacts-builder** - Convert Design → Code
- **Purpose:** Turn design into actual HTML/CSS code
- **When to use:** Ready to build design into working code
- **Agents that use it:** Developer (PRIMARY), Designer
- **Output:** HTML/CSS/JavaScript code, responsive templates
- **Prerequisite:** Must complete design first (canvas-design)

### Supporting Skills

#### 6. **algorithmic-art** - Generative & Creative Design
- **Purpose:** Create algorithmic/generative visual designs
- **When to use:** Want unique, algorithm-based creative outputs
- **Agents that use it:** Designer, Creative projects
- **Output:** Generative patterns, algorithmic designs

#### 7. **slack-gif-creator** - Animated Content Creation
- **Purpose:** Create animated GIFs for marketing/communication
- **When to use:** Need animated assets for social/Slack
- **Agents that use it:** Marketing, Designer
- **Output:** Animated GIFs, motion designs

#### 8. **webapp-testing** - QA & Performance Testing
- **Purpose:** Test web applications for quality and performance
- **When to use:** After development, before launch
- **Agents that use it:** QA Tester (PRIMARY), Developer
- **Output:** Test reports, performance metrics, bug lists

#### 9. **pptx** - PowerPoint/Presentation Creator
- **Purpose:** Create presentation decks and slide shows
- **When to use:** Building pitch decks, case studies, proposals
- **Agents that use it:** Business Analyst, Marketing
- **Output:** PowerPoint presentations, slides

#### 10. **docx** - Document Creation
- **Purpose:** Create formatted documents (Word/PDF)
- **When to use:** Generate reports, case studies, documentation
- **Agents that use it:** Business Analyst, Requirements Specialist
- **Output:** Formatted documents, case studies, reports

#### 11. **pdf** - PDF Generation & Manipulation
- **Purpose:** Create and manage PDF files
- **When to use:** Generate design specs PDFs, documentation
- **Agents that use it:** Designer, Business Analyst, QA Tester
- **Output:** PDF documents, design specifications, reports

#### 12. **skill-creator** - Create Custom Skills
- **Purpose:** Create new custom skills for specialized workflows
- **When to use:** Need specialized skill not in library
- **Agents that use it:** You (to create new skills)
- **Output:** New skill files you can use with agents

#### 13. **mcp-builder** - Create MCP (Model Context Protocol) Tools
- **Purpose:** Build tools agents can automatically call
- **When to use:** Want agents to execute skills automatically
- **Agents that use it:** All (if MCP tools created)
- **Output:** MCP server, automated tool calling

---

## 🔄 Agent-Skill Mapping Matrix

| Agent | Primary Skills | Secondary Skills | When Used |
|-------|---|---|---|
| **Requirements Specialist** | `docx`, `pptx` | `skill-creator` | Create PRD documents |
| **Architect** | `skill-creator` | `canvas-design` | Plan technical architecture |
| **Designer** | `brand-guidelines` → `canvas-design` → `theme-factory` | `web-artifacts-builder`, `algorithmic-art` | Full design workflow |
| **Developer** | `web-artifacts-builder` → `webapp-testing` | `mcp-builder`, `pptx` | Build & test code |
| **QA Tester** | `webapp-testing` | `pdf`, `docx` | Validate quality |
| **Marketing** | `pptx` → `docx` → `slack-gif-creator` | `brand-guidelines` | Create marketing materials |
| **Business Analyst** | `pptx` → `docx` | `pdf` | Build pitch decks & proposals |

---

## 🎨 Designer Skill Workflow (Most Important)

When Designer Agent runs, it should execute skills in this order:

### **Designer Skill Sequence:**

```
1. START: Design Request Received
   ↓
2. Run BRAND-GUIDELINES Skill
   Input: Project brief + target audience
   Output: Brand personality, colors, typography
   ↓
3. Run CANVAS-DESIGN Skill
   Input: Brand guidelines + design requirements
   Output: Wireframes + design specifications
   ↓
4. Run THEME-FACTORY Skill (if custom colors needed)
   Input: Brand guidelines + color preferences
   Output: Complete color palette + design tokens
   ↓
5. Run FRONTEND-DESIGN Skill (if components needed)
   Input: Design specifications + component requirements
   Output: UI component designs + interaction specs
   ↓
6. (Optional) Run WEB-ARTIFACTS-BUILDER Skill
   Input: Final design specs
   Output: Working HTML/CSS code
   ↓
7. END: Complete design deliverables
```

---

## 💡 How to Use Skills with Designer Agent

### **Method 1: Manual Skill Execution (Current)**

Designer mentions which skills to run:

```
DESIGNER OUTPUT:
"To proceed with this design, execute these skills in order:
1. brand-guidelines - Define brand voice and visual identity
2. canvas-design - Create wireframes and specifications
3. theme-factory - Generate color palette"
```

Then you manually run each skill.

### **Method 2: Automated Skill Workflow (Using MCP)**

Designer automatically calls skills (requires MCP setup):

```
DESIGNER (with MCP enabled):
"Running skill sequence...
→ Executing brand-guidelines...
→ Executing canvas-design...
→ Executing theme-factory...
→ Design complete!"
```

---

## 🚀 Creating Custom Skills

Use the `skill-creator` skill to build custom skills for your needs.

### When to Create Custom Skills:

1. **Inspiration Research Skill** - Automate website research analysis
2. **Client Onboarding Skill** - Structured client intake process
3. **Design QA Skill** - Specialized design quality checks
4. **Pitch Deck Builder Skill** - Custom pitch deck templates
5. **Portfolio Generator Skill** - Auto-create case study formats

### Custom Skill Template:

```markdown
---
name: your-skill-name
description: What this skill does and when to use it
license: MIT (or your license)
---

# Your Custom Skill

## When to Use
[When Designer/Agents should call this skill]

## How to Use
[Step-by-step instructions]

## Expected Output
[What the skill produces]

## Prerequisites
[What must be done before]

## Next Steps
[What skill to run after]
```

---

## 🎯 Recommended First Custom Skill: Design Inspiration Research

### Create This Skill First:

**Purpose:** Automate website inspiration analysis and research

**File:** `/skills/skills/design-inspiration-research/SKILL.md`

**Should Include:**
1. Website research methodology
2. Design analysis framework
3. Inspiration extraction patterns
4. Multi-direction suggestions
5. Design language synthesis

This skill will:
- Guide Designer to research websites
- Extract design principles from inspirations
- Suggest 3 creative directions
- Create design language documents

---

## 📋 Skill Execution Checklist

When Designer Agent recommends using a skill:

- [ ] Skill name identified
- [ ] Input data prepared
- [ ] Skill documentation reviewed
- [ ] Prerequisites completed
- [ ] Skill executed
- [ ] Output captured
- [ ] Output fed back to Designer
- [ ] Next skill identified

---

## 🔗 Skill Dependencies

```
brand-guidelines
    ↓
canvas-design ← (depends on brand-guidelines)
    ↓
theme-factory ← (depends on brand-guidelines)
    ↓
frontend-design ← (depends on canvas-design)
    ↓
web-artifacts-builder ← (depends on frontend-design)
    ↓
webapp-testing ← (depends on web-artifacts-builder)
```

---

## ⚡ Quick Reference: Which Skill Do I Need?

| I want to... | Use this skill |
|---|---|
| Define brand colors and style | `brand-guidelines` |
| Create wireframes and specs | `canvas-design` |
| Generate color palettes | `theme-factory` |
| Design UI components | `frontend-design` |
| Turn design into code | `web-artifacts-builder` |
| Test the website | `webapp-testing` |
| Create pitch deck | `pptx` |
| Create documents | `docx` or `pdf` |
| Make animated GIFs | `slack-gif-creator` |
| Create new skill | `skill-creator` |

---

## 🎓 Next Steps

1. **Review each skill** - Open `/skills/skills/[skill-name]/SKILL.md`
2. **Understand skill structure** - See references, scripts, assets folders
3. **Create custom skill** - Use skill-creator to build Design Inspiration Research skill
4. **Integrate with Designer** - Update Designer Agent to call skills
5. **Test workflow** - Run complete design with skill sequence

**Ready to create your first custom skill?** I'll guide you through it!
