# ⚡ Copy-Paste Prompts (Bookmark This!)

All the prompts you need - just copy, paste, and use.

---

## Agent Commands

```bash
ollama run mistral          # Best overall
ollama run neural-chat      # Fastest
ollama run llama2           # Most detailed
exit                        # Quit agent
```

---

## ✅ Quick Skip Checklist (Use Only What You Need)

- **Need a PRD or clear scope?** → Use Requirements
- **Need UI/UX or visuals?** → Use Designer
- **Need technical plan/stack?** → Use Architect
- **Need implementation plan?** → Use Developer
- **Need QA or accessibility review?** → Use QA
- **Need marketing content?** → Use Marketing
- **Need pricing/pitch/strategy?** → Use Business

**Rule:** If you don't need it, skip it.

---

## Requirements Agent Prompt

```
PROJECT IDEA: [Your idea in 2-3 sentences]

Please ask me 8-10 detailed questions to understand:
1. Who is the target user?
2. What problem are we solving?
3. What's our success criteria?
4. What's the timeline?
5. What's the budget?

Then write a comprehensive PRD with:
- Project Overview
- Target Users & Personas
- Problem Statement
- Solution Overview
- Key Features
- Success Metrics
- Timeline & Constraints
- Risks & Mitigation
- Next Steps
```

---

## Designer Agent Prompt

```
HERE'S OUR REQUIREMENTS:
[Copy PRD from Requirements Agent above]

Create a detailed design specification with:
1. Homepage layout (wireframe description)
2. Key UI components with measurements
3. Color palette (provide hex codes)
4. Typography system (fonts, sizes, weights)
5. Responsive design approach (mobile/tablet/desktop)
6. Accessibility features (contrast, labels, etc.)
7. Interaction design (hover states, animations)

Be very specific with colors, sizes, and layouts. Include measurements.
```

---

## QA/Testing Agent Prompt

```
HERE'S OUR DESIGN:
[Copy design from Designer Agent above]

Test this design for:
1. Accessibility (WCAG 2.1 AA standard)
2. Mobile responsiveness (all screen sizes)
3. User experience issues
4. Missing states (error, loading, empty)
5. Performance concerns
6. Usability problems

For each issue: describe it, rate severity (Critical/High/Medium/Low), suggest fix.

Format each as:
ISSUE | SEVERITY | DESCRIPTION | FIX SUGGESTION
```

---

## Marketing Agent Prompt

```
PROJECT COMPLETED: [Your project name]
TARGET AUDIENCE: [Who should care?]

Create a LinkedIn case study with:
1. Compelling headline (hook them immediately)
2. Problem you solved (context)
3. How you solved it (your approach)
4. Results & outcomes (what changed)
5. Key learnings (what you discovered)
6. Call to action (what you want readers to do)

Make it engaging and specific. Include numbers/metrics if possible.
```

---

## Business Agent Prompt

```
MY SERVICE: [What do you offer?]
TARGET CUSTOMER: [Who buys it?]
MY COSTS: [Time/money to deliver]
MARKET POSITION: [Premium/Budget/Mid-market]

Create for me:
1. Three pricing tiers (Basic/Professional/Premium) with features
2. Suggested price points ($)
3. Pitch deck outline (10-12 slides)
4. Financial projection (Year 1, month by month)

Make it realistic and defensible.
```

---

## Architect Agent Prompt

```
REQUIREMENTS:
[Copy PRD from Requirements Agent]

Design the technical architecture with:
1. System components (what parts exist?)
2. Technology recommendations (what to build with?)
3. Integration points (what connects?)
4. Scalability approach (what if it grows?)
5. Security considerations
6. Performance optimization
7. Deployment strategy

Explain each choice and why it's the best option.
```

---

## Developer Agent Prompt

```
ARCHITECTURE:
[Copy architecture from Architect Agent]

Create a development roadmap with:
1. Phase 1 (core features, duration)
2. Phase 2 (secondary features, duration)
3. Phase 3 (polish & launch, duration)
4. Sprint breakdown (1-2 weeks per sprint)
5. Team requirements
6. Risk mitigation
7. Testing strategy

Include realistic timelines and dependencies.
```
---

## File Naming

```
[DATE]_[AGENT]_[PROJECT]_[PHASE].md

Example:
Feb1_REQUIREMENTS_FitTrack.md
Feb1_DESIGNER_FitTrack.md
Feb2_QA_FitTrack.md
```

---

## Save Location

```
../SHARED-MEMORY/conversations/[your-file-name].md
```

---

## That's It!

Copy any prompt above, paste into terminal, use. For full docs, see SETUP-GUIDE.md
