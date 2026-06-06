# Claude-Code-with-OpenRouter-in-a-Sandbox

## Objective
The video demonstrates how to set up an isolated sandbox environment using Docker and OpenRouter to run Claude Code and test configurations without changing the host operating system.

[Claude-Code-with-OpenRouter-in-a-Sandbox]([https://link-url-here.org](https://youtu.be/gnEhNpar1_M))


## Prerequisites
To follow this setup, you will need:

An OpenRouter account: An API key must be generated to manage access to LLM models.

Docker Desktop: Required to host and run the containerized sandbox environment.

## Step-by-Step Installation
### 1. Set Up the Sandbox Environment
A pre-configured Ubuntu Jammy Desktop container image (kasmweb/ubuntu-jammy-desktop) is pulled from Docker Hub.

The container is run with specific flags to expose a port (such as 6901) and map local directories. This approach ensures files and configurations remain persistent even if the container or Docker Desktop restarts.

### 2. Access and Update the Desktop
Open the browser and visit the local address (https://localhost:6901) to access the Ubuntu desktop GUI.

Launch the built-in terminal as the root user and execute system updates (sudo apt-get update).

### 3. Install Claude Code CLI
Use the curl command below to download and install the Claude Code CLI tool within the sandbox environment:

Bash
curl -fSSL https://claude.ai/install.sh | bash

### 4. Configure Visual Studio Code
* Open the pre-installed Visual Studio Code within the container.
* Install the **Claude Code for VS Code** extension.
* Create a project folder structure and set up a `.claude` directory containing a `settings.local.json` file.
* Inside this file, set the `ANTHROPIC_BASE_URL` to point to OpenRouter (`[https://openrouter.ai/api](https://openrouter.ai/api)`), paste your OpenRouter API key into `ANTHROPIC_AUTH_TOKEN`, and leave the native `ANTHROPIC_API_KEY` blank.

---

## Testing the Setup
Once everything is configured, we are asking the model to list current files—through the integrated Claude Code panel in VS Code. The tool correctly leverages OpenRouter to execute tasks inside the isolated workspace.

convert this into md file format

3. Install Claude Code CLI
Within the sandbox terminal, download and install the Claude Code command-line interface tool by running:

Bash
curl -fSSL [https://claude.ai/install.sh](https://claude.ai/install.sh) | bash
4. Configure Visual Studio Code
Open the pre-installed Visual Studio Code editor within your Ubuntu container workspace.

Search for and install the Claude Code for VS Code extension.

Create a primary project directory (e.g., FirstProject), add a subfolder named .claude, and create a file named settings.local.json.

Add the environmental configuration structure to map to OpenRouter's endpoints:

JSON
{
  "env": {
    "ANTHROPIC_BASE_URL": "[https://openrouter.ai/api](https://openrouter.ai/api)",
    "ANTHROPIC_AUTH_TOKEN": "your-openrouter-api-key-here",
    "ANTHROPIC_API_KEY": ""
  }
}


## Testing the Setup
Once configuration files are ready, launch the interactive agent window within Visual Studio Code. You can issue natural language instructions (e.g., asking the tool to List files), which will safely execute commands through the OpenRouter endpoint pipeline directly inside your sandbox workspace.




