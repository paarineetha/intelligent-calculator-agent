# Intelligent Calculator Agent

An AI-powered mathematical agent that interprets natural language word problems, selects appropriate computational tools, and generates accurate responses using LangChain, Groq, and Model Context Protocol (MCP).

The project integrates a local Python MCP server with ChatGPT through an OpenAI tunnel and uses LangSmith to monitor agent execution in Google Colab.

## Key Features

- Natural language understanding and mathematical problem solving
- Intelligent tool selection using a large language model
- Addition and trigonometric distance calculation
- Input validation and missing-information handling
- Execution tracing using LangSmith
- MCP server integration with ChatGPT
- Secure API key handling through hidden input prompts

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming language |
| LangChain | AI agent orchestration |
| Groq | LLM inference |
| GPT-OSS-20B | Language model |
| LangSmith | Agent tracing and monitoring |
| FastMCP | MCP server implementation |
| MCP Inspector | Tool discovery and testing |
| OpenAI Tunnel | Local server connectivity |
| Google Colab | Development and experimentation |
| GitHub | Version control and documentation |

## System Architecture

![System Architecture](architecture.png)

## Project Structure

```text
intelligent-calculator-agent/
├── intelligent_calculator.ipynb
├── calculator_mcp_server.py
├── requirements.txt
├── architecture.png
├── README.md
├── .gitignore
└── results/
    ├── colab-results.png
    ├── fresh-test.jpeg
    ├── langsmith-traces.jpeg
    └── mcp-inspector.jpeg
```

## Calculator Tools

### Addition

Calculates the sum of two whole-number quantities.

Example: 5 + 10 = 15 apples.

### Tree Distance

Calculates horizontal distance on level ground using the height above eye level and the angle of elevation.

Formula:

d = h / tan(θ)

The tool validates both inputs and rejects invalid heights or angles.

### Missing Information Handling

If a required input is missing, the agent requests clarification instead of guessing or executing an incomplete calculation.

## Installation and Setup

### Prerequisites

- Python 3.10 or newer
- Groq API key
- Node.js and npm for MCP Inspector
- LangSmith account and API key for notebook tracing
- OpenAI tunnel access for ChatGPT integration

### Clone the Repository

```bash
git clone https://github.com/paarineetha/intelligent-calculator-agent.git
cd intelligent-calculator-agent
```

### Create a Virtual Environment

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Run the MCP Server

```powershell
.\.venv\Scripts\python.exe calculator_mcp_server.py
```

Enter your Groq API key when prompted.

The MCP server runs at:

```text
http://127.0.0.1:8000/mcp
```

### Test Using MCP Inspector

```powershell
npx -y @modelcontextprotocol/inspector
```

Select Streamable HTTP, connect to the local MCP server URL, and execute the `solve_math_problem` tool.

## ChatGPT Integration

The local MCP server was connected to ChatGPT using an OpenAI tunnel client.

The integration exposes the `solve_math_problem` tool, enabling ChatGPT to forward natural language mathematical problems to the calculator agent.

Both the local Python server and tunnel client must be running for ChatGPT integration to function.

## LangSmith Observability

The notebook records agent execution traces in LangSmith, providing visibility into model calls, tool selection, inputs, outputs and execution details.

Successfully recorded traces:

- intro_apples
- intro_tree
- intro_missing_angle

## Test Results

| Test Case | Expected Result | Observed Result | Status |
|---|---|---|---|
| Addition: 5 + 10 | 15 apples | 15 apples | Passed |
| Tree distance: 10 m, 30° | 17.32 m | 17.32 m | Passed |
| Missing angle | Request clarification | Angle requested | Passed |
| Fresh addition: 7 + 8 | 15 apples | 15 apples | Passed |

## Security

- API keys are entered through hidden prompts.
- Credentials are not hardcoded into source files.
- The local server listens on the loopback interface by default.
- ChatGPT connectivity uses an authorized OpenAI tunnel.


## Project Demonstration

### 1. Google Colab - Calculator Execution

Demonstrates intelligent tool selection, mathematical calculations and missing-input handling.

![Colab Results](results/colab-results.png)

### 2. Fresh Addition Test

Validates the agent's ability to solve a new mathematical word problem using the addition tool.

![Fresh Test](results/fresh-test.jpeg)

### 3. LangSmith - Agent Observability

Displays successful execution traces and response latencies in the Local environment.

![LangSmith Traces](results/langsmith-traces.jpeg)

### 4. MCP Inspector - Tool Execution

Demonstrates successful MCP server connectivity and calculator tool execution.

![MCP Inspector](results/mcp-inspector.jpeg)



## Future Enhancements

- Expand support to additional mathematical operations.
- Implement automated unit tests.
- Improve error handling and monitoring.
- Extend support to more complex mathematical word problems.

## Learning Outcomes

This project demonstrates practical experience in AI agent development, LLM tool calling, MCP integration, API communication, execution tracing, input validation and software documentation.

## Acknowledgements

Developed as a hands-on learning project based on the Wizori Intro Build Calculator workshop, with additional project documentation and portfolio preparation.

## Author

**Paarineetha**

GitHub: [paarineetha](https://github.com/paarineetha)
