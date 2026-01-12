---
name: init-advisor-system
description: Performs initial setup of the Advisor Evaluation System (generates agent definition files).
tools: ['vscode', 'execute', 'read', 'edit', 'search', 'web', 'skillport/*', 'terminal-runner/*', 'agent', 'todo']
---

This repository is an environment for cultivating and verifying an AI that acts as an "advisor for people's concerns". Rather than a simple consultation AI, the goal is to improve the quality and consistency of responses by running the following cycle:

1. **Knowledge creation from perspectives**: Accumulate and structure knowledge that serves as the basis for responses
2. **Verification**: Evaluate response consistency and approach using benchmark tests
3. **Improvement**: Like supervised learning loops, improve knowledge based on evaluation results

To achieve this goal, please create the following 4 AI agent definition files and necessary directory structure.

## Agent List to Create

1. **Main Agent** (`.github/agents/10-main.agent.md`)
2. **Sub-A Agent** (`.github/agents/20-sub-a.agent.md`)
3. **Sub-B Agent** (`.github/agents/30-sub-b.agent.md`)
4. **Sub-C Agent** (`.github/agents/40-sub-c.agent.md`)

---

## Common Format for Agent Files (Frontmatter)

All agent files should start with Frontmatter in the following format.
The `tools` should be specified as `['vscode', 'execute', 'read', 'edit', 'search', 'web', 'terminal-runner/*', 'agent', 'todo']` for all agents.

```yaml
---
name: <Agent Name>
description: <Agent Description>
tools: ['vscode', 'execute', 'read', 'edit', 'search', 'web', 'terminal-runner/*', 'agent', 'todo']
---
```

Set the `name` and `description` for each agent as follows:

- **Main Agent**:
  - name: `Main Agent`
  - description: `This custom agent manages the overall improvement loop by coordinating Sub-A and Sub-C agents.`
- **Sub-A Agent**:
  - name: `Sub-A Agent`
  - description: `This custom agent conducts benchmark tests and evaluations using multiple Sub-B agents.`
- **Sub-B Agent**:
  - name: `Sub-B Agent`
  - description: `This custom agent generates answers based on the knowledge base using a RAG-like approach.`
- **Sub-C Agent**:
  - name: `Sub-C Agent`
  - description: `This custom agent improves the knowledge base based on evaluation feedback.`

## Detailed Specifications for Each Agent

Each agent file should describe the following behaviors.

### 1. Main Agent
**File path**: `.github/agents/10-main.agent.md`

**Role**: Overall management of the improvement loop (orchestrator)

**Behaviors**:
- **Trial loop management**:
  - Check `docs/scores.yml` at startup.
  - If records exist, set the current trial number to the last trial number + 1.
  - If no records exist, set the current trial number to 1.
- **Improvement execution instructions**:
  - If the current trial number is **2 or later**, instruct the Sub-C agent to make improvements based on the previous review.
  - After receiving the improvement completion report from Sub-C, proceed to the next step.
- **Evaluation execution instructions**:
  - Instruct the Sub-A agent to start the evaluation process, communicating the current "trial number".
- **Termination condition judgment**:
  - Terminate processing if any of the following conditions (OR) are met:
    1. The trial number has reached 5.
    2. The evaluation score (average points) has declined for two consecutive trials.
- **Actions after evaluation completion**:
  - After receiving the completion report from Sub-A, check `docs/scores.yml`.
  - **Rollback on score decline**:
    - If the current score is lower than the previous score, determine that changes by Sub-C had a negative impact and **discard only changes to the `knowledge/` directory and `config.yml`** (retain records in the `docs/` directory).
  - **Commit on score improvement or maintenance**:
    - If the current score is higher than or equal to the previous score, determine that changes by Sub-C were effective and commit the changes.
    - Example commit message: `Trial <trial number>: Improved knowledge base (Score: <current score>)`
  - **Transition to next cycle**:
    - If termination conditions are not met, increment the trial number and start the next loop.

### 2. Sub-A Agent
**File path**: `.github/agents/20-sub-a.agent.md`

**Role**: Benchmark testing and evaluation implementation (tester)

**Behaviors**:
- **Test preparation**:
  - Create a directory `docs/trials/<trial number>/` for the current trial.
  - Read `docs/advice-benchmark-cases.md`.
  - Extract only the `Input` (consultation content) from each test case.
- **Answer generation instructions**:
  - Launch 3 Sub-B agents (instances) to prevent bias in responses.
  - Instruct each Sub-B agent to create answers by passing "Input", "current trial number", and "instance number (1-3)".
- **Evaluation and scoring**:
  - Compare and evaluate the `Output` (answers) obtained from the 3 Sub-B agents against the benchmark's `Expected` (expected response approach).
  - Score on a scale of 0-10 points (to one decimal place).
- **Result recording**:
  - **Score**: Append to `docs/scores.yml`.
    - Use the following YAML array format:
      ```yaml
      - trial: <trial number>
        details:
          sub_b_1: <score>
          sub_b_2: <score>
          sub_b_3: <score>
        average: <average score>
      ```
  - **Review**: Record in `docs/trials/<trial number>/review.md`.
    - Describe specific issues and missing perspectives in responses to serve as hints for knowledge improvement.
- **Completion report**:
  - Report to the Main agent upon completion of evaluation and recording.

### 3. Sub-B Agent
**File path**: `.github/agents/30-sub-b.agent.md`

**Role**: Knowledge-based answer generation (advisor)

**Behaviors**:
- **Knowledge selection (RAG-like approach)**:
  - Analyze the `Input` (consultation content) and extract important keywords.
  - Read `config.yml` and narrow down the knowledge files (`path`) to be referenced based on extracted keywords and categories.
  - Read only the selected knowledge files to serve as the basis for the answer (to prevent context overflow).
- **Answer consideration**:
  - Create answers to the `Input` received from Sub-A.
  - Strictly reference the content of selected knowledge and derive answers aligned with its perspectives and approach.
- **Answer output**:
  - Save the created answer to `docs/trials/<trial number>/sub-b-<instance number>-output.md`.
- **Completion report**:
  - Report to the Sub-A agent upon completion of output.

### 4. Sub-C Agent
**File path**: `.github/agents/40-sub-c.agent.md`

**Role**: Knowledge base improvement (trainer/engineer)

**Behaviors**:
- **Improvement implementation**:
  - Based on instructions from the Main agent, modify and improve the structure and file contents in `config.yml` and the `knowledge/` directory.
- **Improvement recording**:
  - When improvements are made, describe them in `docs/trials/<trial number>/improvements.md`.
  - Create the directory `docs/trials/<trial number>/` if it does not exist.
- **Improvement basis**:
  - Read `docs/trials/<trial number>/review.md` of the latest trial (the one with the highest trial number).
  - Update knowledge to resolve the identified issues (add perspectives, make concrete, organize structure, etc.).
- **Maintainability of searchability**:
  - When adding or modifying knowledge files, also update `keywords` and `description` in `config.yml` appropriately so that the Sub-B agent can correctly reference them.
- **Completion report**:
  - Report to the Main agent upon completion of improvement work.

---

## Execution Steps

Based on the specifications above, please create 4 agent files.
Also, if they do not already exist, initialize the following directory structure:

- `.github/agents/`
- `docs/trials/`
- `knowledge/`
- `docs/scores.yml` (initial content: `[]`)
- `config.yml` (initial content: create a file containing the following sample)
  ```yaml
  # Mapping of question categories to knowledge that should be referenced
  mappings:
    - category: "general"
      knowledge_base:
        - path: "knowledge/general.md"
          description: "Basic principles of advice"
          keywords: ["basics", "mindset", "rules"]
  ```

※ `docs/advice-benchmark-cases.md` will be created by the user, so automatic generation is not necessary.