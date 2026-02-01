# 🚀 Your First Workflow (PRD → Design → Testing)

Ready to use your AI agents? Let's walk through a complete project!

## What You're About to Do

You're going to give an AI agent a project description and it will:
1. Ask you clarifying questions (Requirements Agent)
2. Write a PRD (Project Requirements Document)
3. Create a design solution (Designer Agent)
4. Test the solution (Tester Agent)

**Time needed:** ~30 minutes for your first project

---

## Example Project: Design a Fitness App Homepage

Let's use this as our example. You'll follow the same steps for your real projects.

---

## 🎯 Phase 1: Write Your Initial Prompt

### Step 1: Open a New File
1. In VS Code, go to File → New File
2. Save it as: `my-first-project.md` in the root folder

### Step 2: Write Your Project Brief

Copy and paste this (this is a "prompt"):

```
PROJECT BRIEF: Fitness App Homepage Design

CONTEXT:
- Startup: QuickFit
- Target Users: Busy professionals aged 25-45
- Goal: Help users find 15-minute workouts during work breaks
- Primary Platform: Mobile app

CHALLENGE:
Design a mobile app homepage that:
1. Clearly shows available 15-minute workouts
2. Motivates users to take action
3. Is simple and doesn't overwhelm
4. Suggests personalized workouts based on available time

CONSTRAINTS:
- Must load fast
- Works on iPhone and Android
- Simple, modern aesthetic

Please help me create a comprehensive design solution for this homepage.
```

### Step 3: Save the File
Press Ctrl+S (or Cmd+S on Mac) to save.

✅ **Now you have your first prompt written!**

---

## 📋 Phase 2: Requirements Gathering (Requirements Agent)

Your Requirements Agent will ask you questions to clarify the project.

### Step 1: Open Terminal
In VS Code: View → Terminal (or Ctrl+`)

### Step 2: Start the Requirements Agent
Copy and paste this in Terminal:

```bash
ollama run mistral
```

### Step 3: Give the Prompt to the Agent
When you see `>>>`, copy the content from your project file and paste it.

### Step 4: Agent Asks Questions
The agent will ask questions like:
- "What's the user's typical fitness level?"
- "What's your main call-to-action?"
- "Do you want social features?"

**You answer each question.** Copy your answer and paste it.

### Step 5: Save the Conversation
When done:
1. Type `exit`
2. In VS Code, create a new file: `project-1-requirements.md`
3. Copy and paste the entire conversation
4. Save it

✅ **Now you have your first project's requirements documented!**

---

## 🎨 Phase 3: Design Generation (Designer Agent)

Now the Designer Agent will create actual design specifications.

### Step 1: Create a Design Prompt
In VS Code, create a new file: `project-1-design-prompt.md`

Paste this (building on what you learned):

```
DESIGN PHASE: QuickFit Homepage

Based on the requirements we gathered:
[Copy the requirements from Phase 2]

Now please create:
1. Homepage Layout (wireframe description)
2. Key Elements (buttons, cards, etc.)
3. Visual Hierarchy (what stands out)
4. Color Palette (modern, energetic)
5. Typography (fonts and sizes)
6. User Flow (how user moves through the app)
7. Accessibility Features (for all users)

Please be specific with dimensions, colors (hex codes), and spacing.
```

### Step 2: Get Design from Agent
1. Open Terminal: `ollama run mistral`
2. Paste the design prompt
3. Copy the AI's response into a new file: `project-1-design.md`
4. Save it

✅ **You now have a complete design specification!**

---

## ✅ Phase 4: Testing & Validation (Tester Agent)

Time to check for problems!

### Step 1: Create a Testing Prompt
New file: `project-1-testing-prompt.md`

```
TESTING PHASE: QuickFit Homepage Design

Here is the design we created:
[Copy from project-1-design.md]

Please test this design for:
1. Usability (can users find what they need?)
2. Accessibility (works for all users?)
3. Performance (will it load fast?)
4. Mobile compatibility (works on all screen sizes?)
5. Best practices (follows mobile UX principles?)

For each issue found:
- Describe the problem
- Rate severity (Critical, High, Medium, Low)
- Suggest a fix

Format as: ISSUE | SEVERITY | SOLUTION
```

### Step 2: Run the Test
1. Open Terminal: `ollama run mistral`
2. Paste the testing prompt
3. Copy responses into: `project-1-test-results.md`

✅ **You have feedback on your design!**

---

## 📁 Phase 5: Organize Your Project

Create a folder for project 1:

In VS Code File Explorer:
1. Right-click → New Folder: `projects`
2. Inside, create: `project-1-quickfit`
3. Move all your files there:
   - my-first-project.md
   - project-1-requirements.md
   - project-1-design.md
   - project-1-test-results.md

Your structure should look like:
```
AI-Agent-System/
├── projects/
│   └── project-1-quickfit/
│       ├── my-first-project.md
│       ├── project-1-requirements.md
│       ├── project-1-design.md
│       └── project-1-test-results.md

Shared memory (outside this folder): `../SHARED-MEMORY/`
```

✅ **Everything is organized!**

---

## 🎯 What You've Accomplished

- ✅ Gathered requirements from an AI specialist
- ✅ Got a complete design specification
- ✅ Tested the design for problems
- ✅ Organized everything in folders
- ✅ Created a repeatable process

---

## 📝 Save Your Best Prompts

Did you create prompts you really liked? Add them to your prompt library!

### Save a Great Prompt
1. Go to: `../SHARED-MEMORY/prompt-library` folder
2. Create a new file: `fitness-app-design-prompt.md`
3. Copy your best prompt there
4. At the top, add:
```
# Fitness App Design Prompt
DATE CREATED: Feb 1, 2026
PROJECT: QuickFit
SUCCESS LEVEL: High (reusable for other apps)
TAGS: #design #mobile #fitness #prompt
```

Now you can reuse this prompt for similar projects!

---

## 🧠 Your Memory System (Shared)

Want the agent to remember this project for next time?

1. Create: `../SHARED-MEMORY/project-learnings/project-1-learnings.md`
2. Write what you learned:
```
# QuickFit Project - Key Learnings

WHAT WORKED WELL:
- Specific target user helped AI create focused design
- Asking about constraints saved time later
- Testing phase caught mobile issues

WHAT TO IMPROVE NEXT TIME:
- Should define color palette before design phase
- Need to ask about budget earlier
- Consider competitor analysis

KEY INSIGHTS FOR FUTURE PROJECTS:
- Fitness apps need simple UX (users are in workout mode)
- Accessibility is critical for accessibility (users at different fitness levels)
```

---

## 🚀 Next Steps

### Option 1: Start Another Project
Just repeat this workflow with a new project!

### Option 2: Learn Advanced Features
Go to: [Agent Descriptions](./04-AGENTS-OVERVIEW.md)

### Option 3: Set Up Marketing
Go to: [Marketing Agent Guide](./05-MARKETING-AGENT.md)

---

## Summary

You've successfully:
1. ✅ Written a project brief
2. ✅ Got requirements from an AI specialist
3. ✅ Got design specifications
4. ✅ Got design tested
5. ✅ Organized everything
6. ✅ Saved learnings for future

**This is the process you'll repeat for every project.**

---

**Ready for more?** Go to [Agent Descriptions](./04-AGENTS-OVERVIEW.md)
