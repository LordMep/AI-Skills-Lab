# AI-Skills-Lab
A Compilation of AI skills, Commands, and Agents I made to learn how to use AI in programming.
I am still learning how to create good skills and Agents, these are test pieces to figure out how they work. I am referencing Matt Pocock's skills github. I'm referencing instead of copying because I don't think I'll learn anything if I just copy his skills and use them. Instead I am reverse engineering them and referencing them when creating my own skills.

## The next planned skills
- learning how to make retro. AI suggests improvements to the repo.
- custom Spec. AI drafts a spec sheet that is both human readable for planning/editing and something another AI can use to build the project
- Ticketing system. AI separates spec into tickets for the AI to get through. this allows multiple agents to work on the same codebase
- PR. AI pull requests that a human can verify.

## Librarian Agent
You give it a raw idea like "spiderman but he has 6 arms" and the AI parses through your ideas library to find the correct folder for it. It also creates a .md file for it if need be.

It is meant to be used in tandem with a context.md file that describes folders so the AI has an idea of where to look instead of reading the entire library.

#Depreciated

## /idea and library
this was how i was going to add ideas to the ideas library until i found out about agents. 

A command is what you use / to call in your prompt window

A skill is what is used when the AI deems fit or when you invoke it with a command. It basically just copy and pastes a prompt into your session

An Agent has a prompt built into it so that every session created using the agent follows the same principles without needing to run a command. similar to a soul.md file in hermes. In opencode your mode switch (build/plan) are agents, which confused me at first until I built an agent.
