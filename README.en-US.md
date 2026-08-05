

# agent-lab

## Overview
This project is primarily used for learning, experimenting with, and exploring agents.

## Directory Structure
* src/chat: tasks or features related to prompt engineering
* src/common: common components, e.g., logging, utility functions, etc.
* src/config: project configuration
* src/data: test data directory (not committed)
* src/tools: tools required by the agent
* src/agent: implemented agents
* src/component: basic components
* src/llm: provides LLM API interfaces
* src/test: functional testing module

## Running Commands
This project is organized using the [pyouter](https://github.com/fanfeilong/pyouter) framework, with all features managed in a tree structure. The program entry point is `./src/main.py`

Blogs introducing pyouter:
* [Practice with pyouter, a project framework management tool](https://blog.csdn.net/qq_43576728/article/details/140461789)
* [Open-source mini-project: pyouter 0.0.1 released](https://blog.csdn.net/huanhuilong/article/details/121481377)

Command example: `python main.py agent_lab.test.agent.react` tests the ReAct agent. The identifier `agent_lab.test.agent.react` is explained as follows:
* agent_lab: project root node
* test: indicates this is a functional test
* agent: indicates this is an agent
* react: indicates this is the ReAct agent

To view all supported commands, run `python main.py agent_lab -i` to print them, as shown below.
The `action` entries are the leaf nodes of the tree structure, representing all executable features, as detailed below (printed on 2025-12-04):
```
[pyouter] ->router2: agent_lab
[pyouter]   ->router2: agent_lab.test
[pyouter]     ->router2: agent_lab.test.llm
[pyouter]     ->router2: agent_lab.test.tools
[pyouter]     ->router2: agent_lab.test.agent
[pyouter]       ->action: agent_lab.test.llm.hello_agent
[pyouter]       ->action: agent_lab.test.tools.search
[pyouter]       ->action: agent_lab.test.agent.react
[pyouter]       ->action: agent_lab.test.agent.plan_and_solve
[pyouter]       ->action: agent_lab.test.agent.reflection
```

## Currently Supported Agents (Paradigms)
- [x] ReAct: `python main.py agent_lab.test.agent.react`
- [x] Plan and Solve: `python main.py agent_lab.test.agent.plan_and_solve`
- [x] Reflection: `python main.py agent_lab.test.agent.reflection`

## Currently Supported Tools
- [x] search - SerpApi: `python main.py agent_lab.test.tools.search`

## Notes
You need to configure the parameters in the `.env` file based on `.env.example` in the project's root directory (create the `.env` file yourself in the root directory).
