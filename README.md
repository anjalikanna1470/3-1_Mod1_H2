# 🧠 AI Agent Workflow Lab — 3-1 Mod1 H2

A rule-based AI Agent Workflow application developed using Kotlin and Android. The project demonstrates the basic architecture of an intelligent agent using the Perception → Reasoning → Action workflow.

## 📱 Project Overview

This project demonstrates how an AI agent can process a user's input through three major stages:

```text
Perception
     ↓
Reasoning
     ↓
Action
The application accepts a user command, normalizes and analyzes the input, determines the appropriate rule, and performs the corresponding action.

✨ Features
Rule-based AI agent
Perception stage
Reasoning stage
Action execution stage
Greeting detection
Current time detection
Current date detection
Goodbye detection
Thank-you response
Unknown command handling
Simple Android UI
Real-time result display
🛠️ Technologies Used
Kotlin
Android Studio
XML
AndroidX
Material Components
ConstraintLayout
View Binding
Java Date/Time formatting
🧠 Agent Architecture
                User Input
                    │
                    ▼
             ┌──────────────┐
             │  Perception  │
             │              │
             │ Normalize    │
             │ Input        │
             └──────┬───────┘
                    │
                    ▼
             ┌──────────────┐
             │   Reasoning  │
             │              │
             │ Rule         │
             │ Matching     │
             └──────┬───────┘
                    │
                    ▼
             ┌──────────────┐
             │    Action    │
             │              │
             │ Execute      │
             │ Response     │
             └──────┬───────┘
                    │
                    ▼
               AgentResponse
                    │
                    ▼
                Android UI
🔄 Workflow
1. Perception

The Perception component receives the user's input and:

Removes unnecessary spaces
Converts the input to lowercase
Produces normalized input
2. Reasoning

The Reasoning component checks the normalized input against predefined rules.

Supported rules include:

User Input	Detected Rule
Hello / Hi	GREETING
Time	TIME
Date	DATE
Bye	GOODBYE
Thank you	THANKS
Other input	UNKNOWN
3. Action

The Action component executes the selected rule.

Examples:

GREETING → Greeting response
TIME → Current time
DATE → Current date
GOODBYE → Goodbye response
THANKS → Thank-you response
UNKNOWN → Unable to understand response
