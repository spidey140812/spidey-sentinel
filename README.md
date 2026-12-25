# SPIDEY SENTINEL

AI agents that plan, fix and review Python code, with a security shield on every step.

## Features
- Planner, Coder and Reviewer agents (Gemini) sharing one context
- Shield: blocks common prompt-injection phrases, hides likely secrets, refuses to run code that uses risky calls
- Code runs only after you approve it (8-second limit)
- Live activity log; installable as a desktop web app

## Run it
```bash
pip install -r requirements.txt
export GEMINI_API_KEY=your_key    # Windows cmd: set GEMINI_API_KEY=your_key
python sentinel.py
```
Open http://127.0.0.1:5000. Without a key it runs in demo mode with placeholder answers.

## How it works
Browser → Flask server → Shield → Planner → Coder → Reviewer → user approval → test run

## Limitations
The shield uses pattern matching and can be bypassed. Test execution is not a real sandbox, so read code before approving it.

## Built with
Python, Flask, Gemini API, HTML, CSS and JavaScript. Built with help from an AI assistant (Claude).
