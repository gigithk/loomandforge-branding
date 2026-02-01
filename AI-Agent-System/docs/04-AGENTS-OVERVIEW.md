# 👥 Your AI Agents Explained

You have 7 specialized agents. Each has a specific job. Think of them as your team.

---

## 1️⃣ Requirements Engineering Specialist

**What This Agent Does:**
- Asks you questions about your project
- Makes sure you've thought of everything
- Writes a PRD (Project Requirements Document)
- Clarifies vague ideas

**When to Use:**
- At the START of every project
- When you're not sure what you want
- When you need professional documentation

**Example Questions They Ask:**
- "Who is your target user, specifically?"
- "What's the main problem you're solving?"
- "What success looks like in 3 months?"

**Sample Prompt:**
```
I want to create a mobile app for pet owners.
Please ask me detailed questions to understand:
1. The main problem we're solving
2. Who our ideal users are
3. What features matter most
4. Success metrics

Then write a PRD based on my answers.
```

---

## 2️⃣ Technical Architect

**What This Agent Does:**
- Plans system architecture and design
- Recommends technology stacks
- Identifies scalability strategies
- Plans implementation roadmap
- Analyzes technical risks

**When to Use:**
- After requirements are clear
- Before development starts
- When planning technical approach

**Example Output:**
- Technology recommendations
- System architecture diagrams
- Scalability plan
- Implementation roadmap
- Risk analysis

**Sample Prompt:**
```
I'm building: [Project]
Requirements: [From Requirements Agent]
Expected scale: [How many users]

Please create:
1. Technology stack recommendation
2. System architecture
3. Scalability plan
4. Implementation phases
5. Risk analysis
```

---

## 3️⃣ Designer / Design Architect

**What This Agent Does:**
- Creates complete UX/UI design specifications
- Generates wireframes and layouts
- Suggests colors, typography, spacing
- Ensures consistency across the design
- Recommends design best practices

**When to Use:**
- After architecture is planned
- When you need visual direction
- When you want to validate UX approaches

**Example Output:**
- Homepage layout wireframe
- Color palette with hex codes
- Typography recommendations
- Component library
- User flow diagrams

**Sample Prompt:**
```
Based on these requirements:
[Paste requirements]

Please create a complete design specification including:
1. Homepage layout (dimensions, spacing)
2. 5 main UI components
3. Color palette
4. Typography system
5. Responsive design approach for mobile/desktop
```

---

## 4️⃣ Developer / Development Engineer
6
**What This Agent Does:**
- Creates development implementation plans
- Designs code architecture and structure
- Plans development phases and sprints
- Estimates effort and timeline
- Creates testing strategies

**When to Use:**
- After architecture is approved
- Before development starts
- When planning how to build it

**Example Output:**
- Code architecture and folder structure
- Sprint breakdown (what gets built when)
- Module dependencies
- Development timeline
- Resource requirements

**Sample Prompt:**
```
Architecture: [Paste from Architect Agent]
Team size: [# developers]
Timeline: [When needed]

Please create:
1. Code structure and modules
2. Development sprint plan
3. Effort estimates
4. Testing strategy
5. Deployment plan
```

---

## 5️⃣ QA/Testing Specialist

**What This Agent Does:**
- Reviews designs for problems
- Checks for user experience issues
- Validates accessibility standards
- Catches edge cases
- Suggests improvements

**When to Use:**
- After design is complete
- Before showing to users
- To catch problems early

**Issues They Find:**
- Accessibility problems (color contrast, screen readers)
- Mobile responsiveness issues
- Unclear navigation
- Missing edge cases
- Performance concerns

**Sample Prompt:**
```
Here's our design:
[Paste design specifications]

Please thoroughly test this for:
1. WCAG accessibility compliance
2. Mobile responsiveness
3. User confusion points
4. Performance issues
5. Edge cases (what if user has no internet?)

For each issue: describe it, rate severity, suggest fix.
```

---

## 4️⃣ Marketing Specialist Agent

**What This Agent Does:**
- Creates LinkedIn posts
- Writes social media content
- Develops marketing copy
- Creates case studies
- Generates press releases

**When to Use:**
- When you need marketing content
- Weekly for social media
- After completing projects

**Example Content They Create:**
- LinkedIn thought leadership posts
- Twitter/X threads
- LinkedIn company updates
- Case study descriptions
- Before/after problem-solution posts

**Sample Prompt:**
```
I just completed a design project for a fitness startup.
The problem: Users couldn't find time for workouts.
The solution: Simple 15-minute workout app design.

Create:
1. LinkedIn post (engaging, professional)
2. Twitter thread (bite-sized insights)
3. Company update for our website
4. Case study outline

Make it show our expertise in mobile UX.
```

---

## 7️⃣ Business Analyst Agent

**What This Agent Does:**
- Creates pricing models
- Writes pitch decks (outline)
- Develops business cases
- Creates financial projections
- Develops go-to-market strategies

**When to Use:**
- When pitching to clients
- When planning new services
- When justifying investments

**Example Output:**
- Pricing tier structures
- Pitch deck outlines
- ROI calculations
- Market analysis
- Competitive positioning

**Sample Prompt:**
```
I'm planning a design consultancy focused on customer experience mapping.

Help me create:
1. Three pricing tiers (starter, professional, enterprise)
2. Pitch deck outline (for potential clients)
3. Value proposition statement
4. Competitive advantages vs. other agencies
5. First-year financial projections

My target: Growing from solo to team of 5 within 2 years.
```

---

## 8️⃣ Project Manager/Workflow Coordinator

**What This Agent Does:**
- Manages project timelines
- Coordinates between agents
- Identifies blockers
- Tracks progress
- Provides status updates

**When to Use:**
- Managing multiple projects
- Tracking progress
- Getting status reports

**Sample Prompt:**
```
Here are my active projects:
1. QuickFit app - in design phase
2. Healthcare CX mapping - in requirements
3. E-commerce redesign - in testing

Please:
1. Give me a status update on each
2. Identify any blockers
3. Recommend next steps
4. Create a timeline for all three
```

---

## 🔄 How They Work Together

### Typical Project Flow (Full Development):

```
YOU START
    ↓
REQUIREMENTS AGENT (asks questions, writes PRD)
    ↓
ARCHITECT AGENT (plans technical solution)
    ↓
DESIGNER AGENT (creates design spec)
    ↓
DEVELOPER AGENT (plans implementation)
    ↓
TESTING AGENT (finds problems in design/code)
    ↓
DESIGNER AGENT (revises design if needed)
    ↓
DEVELOPER BUILDS CODE
    ↓
TESTING AGENT (validates final build)
    ↓
MARKETING AGENT (creates case study)
    ↓
BUSINESS ANALYST (calculates ROI)
    ↓
YOU DELIVER TO CLIENT
```

### For Design-Only Projects:

```
YOU START
    ↓
REQUIREMENTS AGENT (gathers requirements)
    ↓
ARCHITECT AGENT (high-level technical approach)
    ↓
DESIGNER AGENT (creates design)
    ↓
TESTING AGENT (validates design)
    ↓
MARKETING AGENT (case study)
    ↓
YOU DELIVER
```

---

## 💡 Agent Personas & Styles

Each agent has a distinct personality to give you better output:

### Requirements Agent Personality:
- Professional, thorough, strategic
- Asks follow-up questions
- Thinks like a business consultant

### Designer Agent Personality:
- Creative, detail-oriented, visual
- Thinks about aesthetics and usability
- CWhat's the best technical approach?" | Architect |
| "I need a UX/UI design" | Designer |
| "How do we build this?" | Develop

### Testing Agent Personality:
- Critical, methodical, thorough
- Finds problems others miss
- Thinks like a quality assurance expert

### Marketing Agent Personality:
- Engaging, storytelling, persuasive
- Thinks about audience emotions
- Creates compelling narratives

### Business Agent Personality:
- Strategic, financial, analytical
- Thinks in metrics and ROI
- Creates data-driven proposals

---

## 🎯 Quick Reference: Which Agent to Use When?

| Situation | Use This Agent |
|-----------|----------------|
| "I have an idea but don't know where to start" | Requirements |
| "I know what I want, need a design" | Designer |
| "We've designed it, is it good?" | Testing |
| "I need LinkedIn content" | Marketing |
| "What should we charge?" | Business |
| "Where are we on all projects?" | Project Manager |

---

## 📝 Creating Effective Prompts for Each Agent

### For Requirements Agent:
```
[Describe your idea]

Please ask me questions to clarify:
1. [Specific area 1]
2. [Specific area 2]
3. [Specific area 3]

Then create a PRD with sections for:
- Overview
- Target Users
- Problems Solved
- Success Metrics
- Timeline
```

### For Designer Agent:
```
[Paste the PRD from Requirements Agent]

Create a design specification with:
1. Wireframes (layout descriptions)
2. Visual design (colors, fonts)
3. Components
4. User flows
5. Responsive approach

Use professional language and specific measurements.
```

### For Testing Agent:
```
[Paste the design from Designer Agent]

Test for:
1. UX issues
2. Accessibility
3. Performance
4. Mobile compatibility
5. Missing features

Format: ISSUE | SEVERITY | SOLUTION
```

---

## 🚀 Next Steps

Ready to try an agent? Go back to: [Your First Workflow](./03-FIRST-WORKFLOW.md)

Want to set up marketing? Go to: [Marketing Agent Setup](./05-MARKETING-AGENT.md)

---

## 📚 Remember

- Each agent has expertise in their area
- You can use them in any order
- Save conversations for future reference
- The more context you give, the better they work
- Your feedback improves their next response
