# AI Turing Test and CAPTCHA Implementation

This repository contains implementations of two AI-related concepts:

1. **Turing Test Simulation Game**
2. **Text Distortion CAPTCHA System**

## Author

Kushal Pandey (SE24UCSE068)

---

# 1️⃣ Turing Test Game

This program simulates the **Turing Test** proposed by Alan Turing.

The user interacts with an AI system and must guess whether the response came from:

- a Human
- a Machine

The AI responses are generated dynamically using an LLM API.

### Game Features

- Random human/AI role assignment
- Score tracking
- Timer for each round
- Interactive gameplay

### Running

pip install groq
python turinTest-imple.py

---

# 2️⃣ CAPTCHA Implementation

This project implements a **text distortion CAPTCHA** system.

Features:

- Random string generation
- Distorted image CAPTCHA
- User validation
- Redirect to Google after successful verification

### Running

pip install captcha pillow
python captcha-imple.py