# Multi-Agent Mobile App Ideation Demo

This project demonstrates how to build a multi-agent system using Large Language Models (LLMs) to simulate a real product development team for mobile applications.

Instead of using a single prompt, we create multiple AI agents with different roles that collaborate, critique, and refine ideas iteratively.

## Main Idea

In real-world product development, ideas are not created in isolation—they evolve through discussion between different roles.

This project simulates that process using AI agents:

* **Product Manager:** generates an app idea
* **UX Designer:** critiques usability and user experience
* **Engineer:** evaluates technical feasibility
* **Business Expert:** analyzes market and monetization
* **Refiner:** improves the idea based on feedback
* **Pitch Agent:** turns the final idea into a startup pitch

The key insight:

A single prompt gives one answer.
Multiple agents enable critique, iteration, and better results.

## Requirements

* Python: 3.10+
* Langchain
* Ollama: llama3

## How to Run

`run_demo("apps for motorcycle travelers")`

You can change the topic to anything:

* fitness apps
* mental health apps
* travel apps
* apps for motorcycle travelers

## How It Works

1. Idea Generation
    * The Product Manager creates an initial mobile app idea
2. Multi-Agent Critique
    * UX, Engineer, and Business agents analyze the idea
3. Refinement Loop
    * The system improves the idea using feedback
    * This loop runs multiple iterations
4. Final Pitch
    * The Pitch Agent generates a startup-style presentation
  
## System Design

This is a simple example of a multi-agent system:

* **Each agent =** LLM + role-specific prompt
* **Shared state =** idea + feedback + iteration
* **Loop =** critique, refine, repeat

This structure is inspired by modern agent frameworks like
LangChain.