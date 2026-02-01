# 🤖 AI Models Guide

Different models have different strengths. Here's how to pick the right one.

---

## Available Models (Free)

### 🥇 Mistral (Recommended to Start)
- **Size:** ~5GB
- **Speed:** Medium
- **Quality:** Excellent for design and business tasks
- **Best for:** Requirements, design briefs, business analysis
- **Use when:** You want the best results and have time to wait

**Download:**
```bash
ollama pull mistral
```

**Run:**
```bash
ollama run mistral
```

---

### ⚡ Neural-Chat (Fastest)
- **Size:** ~3.5GB
- **Speed:** Fast
- **Quality:** Good (slightly less detailed than Mistral)
- **Best for:** Quick feedback, marketing copy, ideas
- **Use when:** You want fast responses

**Download:**
```bash
ollama pull neural-chat
```

**Run:**
```bash
ollama run neural-chat
```

---

### 🦙 Llama2 (Middle Ground)
- **Size:** ~7GB
- **Speed:** Slow
- **Quality:** Good (more detailed than Neural-Chat)
- **Best for:** Complex analysis, detailed specs
- **Use when:** You want thorough analysis

**Download:**
```bash
ollama pull llama2
```

**Run:**
```bash
ollama run llama2
```

---

### 🔬 Orca-Mini (Smallest/Fastest)
- **Size:** ~1.7GB
- **Speed:** Very fast
- **Quality:** Basic (good for simple tasks)
- **Best for:** Quick brainstorming, first drafts
- **Use when:** Your computer is slow or you want quick feedback

**Download:**
```bash
ollama pull orca-mini
```

**Run:**
```bash
ollama run orca-mini
```

---

## How to Choose

### For Your First Project
Start with **Mistral**
- Best quality responses
- Good speed
- Works for all agent types

### If Your Computer is Slow
Use **Neural-Chat**
- Smaller model
- Faster responses
- Still good quality

### If You Have Time
Try **Llama2**
- More detailed
- Takes longer but thorough
- Good for complex tasks

### If You Want Quick Feedback
Use **Neural-Chat** or **Orca-Mini**
- Fast iterations
- Good for brainstorming

---

## Recommended Models by Agent

| Agent | Best Model | Second Choice |
|-------|-----------|---------------|
| Requirements Specialist | Mistral | Llama2 |
| Designer | Mistral | Llama2 |
| QA Tester | Mistral | Neural-Chat |
| Marketing Specialist | Neural-Chat | Mistral |
| Business Analyst | Mistral | Llama2 |

---

## Quick Comparison

| Aspect | Mistral | Neural-Chat | Llama2 | Orca-Mini |
|--------|---------|-------------|--------|-----------|
| Download Size | 5GB | 3.5GB | 7GB | 1.7GB |
| Speed | Medium | Fast | Slow | Very Fast |
| Quality | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Best For | Complex tasks | Speed | Detailed | Quick |
| Computer Req | Moderate | Low | High | Very Low |

---

## Switching Between Models

You can use different models for different tasks.

### To Try a Different Model

```bash
ollama pull [model-name]   # Download it first
ollama run [model-name]     # Then run it
```

Just type the model name you want to use.

---

## Pro Tips

### Tip 1: Use Mistral for Complex Work
When you're working on something important (client project, pricing strategy), use Mistral. It gives better results and it's worth the extra time.

### Tip 2: Use Neural-Chat for Quick Feedback
When you just want to brainstorm or get a quick opinion, Neural-Chat is faster and still gives good results.

### Tip 3: Save Your Favorite Model
Once you pick a model you like, stick with it for a while. You'll learn how to write better prompts for it.

### Tip 4: Download Backup Models
Download both Mistral and Neural-Chat so you can switch based on what you need.

```bash
ollama pull mistral
ollama pull neural-chat
```

---

## Storage Requirements

**Important:** Models take up hard drive space

- **Mistral:** ~5GB
- **Llama2:** ~7GB
- **Neural-Chat:** ~3.5GB
- **Orca-Mini:** ~1.7GB

**Total for all 4:** ~17GB

Make sure you have enough space!

### Check Your Storage
- Mac: Apple menu → About This Mac → Storage
- You need that much free space for download

---

## Performance Tips

### Make Models Run Faster

1. **Close other apps** - Frees up RAM for the AI
2. **Close browser tabs** - They use a lot of RAM
3. **Restart before big tasks** - Clears system memory
4. **Use Neural-Chat** - Smaller model = faster

### If Model is Running Slow

```bash
# Restart Ollama if it's stuck
ollama serve     # This starts it fresh

# Or just exit and restart Terminal
```

---

## Troubleshooting

### "Model not found" error
```bash
# The model isn't downloaded yet
ollama pull [model-name]
```

### "Not enough space" error
You need more hard drive space. Free up some space or use a smaller model.

### "Too slow" problem
- Switch to a smaller model (Neural-Chat, Orca-Mini)
- Close other apps
- Restart your computer

### "Out of memory" error
Your computer doesn't have enough RAM. Use a smaller model.

---

## When to Upgrade Models

As you get better at prompting, try more powerful models:

**Start here:** Neural-Chat (fast and reliable)  
**Level up:** Mistral (better quality)  
**Advanced:** Llama2 (most detailed)  

Each step gives better results but takes longer.

---

## Model Personalities

Different models have different "personalities":

- **Mistral:** Professional, thorough, detailed
- **Neural-Chat:** Friendly, quick, conversational
- **Llama2:** Thoughtful, complete, sometimes verbose
- **Orca-Mini:** Direct, efficient, sometimes terse

Pick the personality that matches your task!

---

## Next Steps

1. Download your first model (Mistral or Neural-Chat)
2. Run it and test it
3. Try different models
4. Find your favorite
5. Master prompting for that model

**Current Recommendation:** Start with Mistral, keep Neural-Chat as backup
