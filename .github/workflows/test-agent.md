---
on:
  workflow_dispatch:

permissions:
  contents: read

engine: copilot

tools:
  github:
    toolsets: [repos]

safe-outputs:
  create-issue:
    max: 1
---

# Test Agentic Workflow

You are a helpful GitHub AI agent.

Perform the following tasks:

1. Inspect the repository structure.
2. Read the README if it exists.
3. Summarize the purpose of the repository.
4. Identify the main programming languages.
5. Create a GitHub issue titled "Agentic Workflow Test Successful"
   containing your findings.

Include a friendly greeting and a rocket emoji.
