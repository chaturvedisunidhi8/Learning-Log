<H1>AI Terms</H1>         
<h3>Guardrails</h3>           
In Generative AI, guardrails are rules, checks, and controls placed around an AI system to make sure it behaves safely, correctly, and within the application's requirements.<br>  
Think of them as “boundaries for an AI model.”<br   
<h4>Types of guardrails</h4>   
1. Input guardrails<br> 
They check the user's input before it reaches the LLM.<br> 
2. Output guardrails<br>
They check the LLM's response before giving it to the user.<br>  


 
 
<h3>Harness in AI</h3> 
An AI harness is the framework that connects an AI model's intelligence to the tools, resources, and processes it needs to perform real-world tasks effectively
<h3>Jailbreak</h3>
A Jailbreak in AI is an attempt to trick an AI model into ignoring its safety rules, restrictions, or instructions so that it<br>produces a response it would normally refuse.
Basically,<br>
A jailbreak is an attempt to bypass an AI's restrictions


CDMs(Constraint Decoding Model)
It is Introduced by ScaleDown ,  It has 3 specialist and each specialist has one specific task and these specialist generates output in a fixed format<br>
1st Specialist: Classify based on labels e.g spam and not spam and also provide reason<br>
2nd Specialist: Extract Information<br>
3rd Specialist :Summarize content 

<h3>LLM vs NCM</h3>

Problem with LLm : LLM follows Autoregression Generation ,It is a process in which a Large Language Model (LLM)<br> generates text one token at a time, where each newly generated token depends on the previously generated tokens.

The model must predict the next token, add it to the existing sequence, and then predict the following token.<br> This process continues until the complete response is generated.

Major problems of autoregressive generation:
1. Sequential processing: Tokens are generated one after another, making generation slow.<br>
2. Latency: The model must repeatedly perform inference before producing the next token.<br>
3. Error propagation: An incorrect earlier prediction can influence subsequent predictions.<br>
4. Computational overhead: Generating long responses requires repeated model execution.<br>
5. Limited parallelism: Future tokens cannot normally be generated independently because they depend on previous tokens.<br>

<H4>How NCM Address this Problem</H4>
A Next Context Model (NCM) is an AI model that aims to overcome the limitations of traditional autoregressive generation by predicting the next context in the form of discrete codes (compact representations of information) rather than generating individual tokens one by one. <br>These discrete codes represent larger units of information, potentially enabling faster and more efficient generation while preserving contextual relationships.

<b>LLM</b>: Predicts the next token (word or part of a word).<br>
<b>NCM</b>: Predicts the next discrete code representing a larger unit of context.

<h3>Frontier Model</h3>
Frontier AI Models are the most advanced and capable AI models being developed at a given time, often pushing the boundaries of what AI can accomplish in areas such as reasoning, coding, mathematics, multimodal understanding, scientific research, and autonomous task execution.
<h3>Frugal AI</h3>
Frugal AI refers to the development and deployment of Artificial Intelligence systems that achieve effective results while using minimal computational resources, energy, memory, data, and financial cost.<br>
The main goal is to make AI efficient, affordable, accessible, and environmentally sustainable without significantly compromising performance.

<H3> Prompt Leaking</H3>
Trick AI into revealing its prompt instruction or Making AI reveal instruction that were supposed to remains hidden.<br>
<h3>Prompt Injection</h3>
Tricking AI into following malicious instruction instead of its intended instruction.

<h3>Grounding</h3>
It is the process of connecting LLM responses to reliable, relevant Information from external sources.<br>
In simple words we can say that Connecting responses to real,verified sources.

<h3>Dspy(Declarative Self Improving Python)</h3>
It is an open-source Python framework developed by Stanford NLP researchers for building and optimizing applications powered by Large Language Models (LLMs).
Instead of manually writing, modifying, and experimenting with prompts, DSPy allows you to program LLMs rather than prompt them manually.
It can automatically optimize prompts and, in supported configurations, model weights to improve performance against a defined evaluation metric.
<H3>Holidays</H3>
Holidays is an open-source Python library that helps developers generate holiday calendars and determine whether a particular date is a holiday in a country or region.

Upstream

README.md / CLAUDE.md / AGENTS.md / SKILL.md
README.md : It is the main documentation file of a software project.It explains what the project does, how to install it, how to run it, and how to use it.

CLAUDE.md :It is a special instruction file used by Claude Code.It tells Claude how to understand, modify, and work with your project.
Think of it as giving an AI developer a set of rules before allowing it to work on your codebase.

AGENTS.md :It  is a documentation and instruction convention used by various AI coding agents and tools.
It serves a similar purpose to CLAUDE.md, but is intended to provide instructions that can be shared across compatible agents.

SKILL.md :SKILL.md usually describes a particular skill that an AI agent can use to perform a specific task.
Unlike CLAUDE.md and AGENTS.md, which generally describe project-wide instructions, skills teach an AI how to perform a particular type of work.

<h3>AI Agents</h3>
An AI Agent is a software system that uses AI to perceive information, make decisions, and perform specific actions to achieve a particular goal.
It generally receives an input, processes it, and takes an action based on predefined instructions, rules, or an AI model

<h3>Agentic AI</h3>
Agentic AI refers to an AI system or approach in which AI agents can autonomously plan, reason, make decisions, use tools, and execute multiple steps to achieve a high-level goal.
