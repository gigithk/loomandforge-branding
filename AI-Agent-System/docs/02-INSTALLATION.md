# 📥 Installation Guide (Step-by-Step)

Follow these steps in order. Don't skip any! This will take about 20 minutes.

## Step 1: Install Visual Studio Code (5 minutes)

This is your text editor where you'll write prompts and see results.

### On Mac:
1. Go to: https://code.visualstudio.com
2. Click "Download for Mac"
3. Open the downloaded file
4. Drag Visual Studio Code to Applications folder
5. Open Applications → Visual Studio Code

✅ **You should see a welcome screen**

---

## Step 2: Install Ollama (The AI Engine) (10 minutes)

Ollama lets you run AI models locally on your computer for free.

### On Mac:
1. Go to: https://ollama.ai
2. Click "Download" 
3. Choose "Download for macOS"
4. Open the downloaded file and install (just like any app)
5. When complete, you should see Ollama in your menu bar (top right)

### Test if Ollama installed correctly:
1. Open Terminal (Cmd + Space, type "Terminal", press Enter)
2. Copy and paste this:
```bash
ollama --version
```
3. Press Enter

✅ **If you see a version number, it worked!**

---

## Step 3: Download Your First AI Model (5 minutes)

An AI model is like the "brain" your agents will use.

### Download Mistral (a free, powerful model):
1. Open Terminal
2. Copy and paste this:
```bash
ollama pull mistral
```
3. Press Enter and wait (this downloads ~5GB, might take 5-10 minutes)

✅ **When it says "success", you're done!**

### Alternative Smaller Models (if Mistral is too big):
```bash
ollama pull neural-chat    # Smaller, faster
ollama pull llama2         # Mid-size
```

---

## Step 4: Test Your AI Agent (2 minutes)

Let's make sure everything works!

### Test the AI:
1. Open Terminal
2. Copy and paste this:
```bash
ollama run mistral
```
3. When you see `>>>`, type this:
```
What is the capital of France?
```
4. Press Enter

✅ **If you get an answer, your AI is working!**

### Exit the test:
Type `exit` and press Enter

---

## Step 5: Open Your Project in VS Code (2 minutes)

1. Open Visual Studio Code
2. Go to File → Open Folder
3. Navigate to: `/Users/[YourName]/Documents/My Projects/Project setup/AI-Agent-System`
4. Click Open

✅ **You should see the folder structure on the left side**

---

## Step 6: Get Ready to Use Your Prompts (1 minute)

You're now ready to start using your AI agents!

The system will work like this:
1. You write a prompt in a text file
2. The AI agent reads it
3. The AI responds
4. The conversation is saved for next time

---

## Troubleshooting

### Problem: "ollama command not found"
**Solution:** 
- Make sure Ollama finished installing
- Restart Terminal
- Restart your computer

### Problem: Model download is very slow
**Solution:**
- Your internet connection might be slow
- Try a smaller model like `neural-chat` instead
- This is normal on first download

### Problem: Can't find VS Code
**Solution:**
- Make sure you dragged it to Applications
- Try opening Spotlight (Cmd + Space) and typing "code"

---

## What's Next?

Once you've verified everything works, go to: [Your First Workflow](./03-FIRST-WORKFLOW.md)

---

## Installation Summary Checklist

- [ ] Visual Studio Code installed and working
- [ ] Ollama installed and running
- [ ] An AI model downloaded (mistral, neural-chat, or llama2)
- [ ] You tested the AI and got an answer
- [ ] You can see the project folder in VS Code

**All checked?** → Go to [Your First Workflow](./03-FIRST-WORKFLOW.md)
