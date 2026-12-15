# Using the Model Context Protocol (MCP) in July

```mermaid
graph TD
    subgraph "What is MCP?"
        You[You using July]
        Claude[July assistant]
        
        subgraph "Your Connected Tools"
            Files[📁 Your Files<br/>Documents, folders,<br/>text files]
            Database[📊 Your Data<br/>Spreadsheets,<br/>databases]
            WebServices[🌐 Online Services<br/>GitHub, Slack,<br/>Google Drive]
            Custom[🔧 Custom Tools<br/>Special programs<br/>you've added]
        end
        
        subgraph "What July Can Do"
            Read[Read & Understand<br/>- View your files<br/>- Check your data<br/>- See updates]
            Action[Take Actions<br/>- Search for info<br/>- Create content<br/>- Run commands]
            Templates[Use Templates<br/>- Common tasks<br/>- Saved prompts<br/>- Workflows]
        end
    end
    
    You --> Claude
    Claude -->|"Can I see this file?"| Files
    Claude -->|"What's in my database?"| Database
    Claude -->|"Check my GitHub"| WebServices
    Claude -->|"Run this tool"| Custom
    
    Files --> Read
    Database --> Read
    WebServices --> Action
    Custom --> Templates
    
    style You fill:transparent
    style Claude fill:transparent
    style Files fill:transparent
    style Database fill:transparent
    style WebServices fill:transparent
    style Custom fill:transparent
    style Read fill:transparent
    style Action fill:transparent
    style Templates fill:transparent
```


July now supports the **Model Context Protocol (MCP)**, an open standard designed to allow language models to
interact with external tools and data sources.

MCPs act as a common interface, standardizing the way an AI model can interact with external tools and data
sources. This enables a model to connect to any MCP-compliant tool without requiring custom
integration work. The way this works is via clients and servers. Clients are connected to an AI model and a host
where a user will describe the task needed to be done. These applications hosting client will want to connect
to different data sources to accomplish a task, for example, notion, google sheets, or even custom APIs. These
applications will be connected to a server with prompts, tools, and data sources which will be used to complete
the task.

July is an MCP host that allows you to download different clients and servers and use them to accomplish a task.

This document outlines the benefits, risks, and implementation of MCPs within July.

## Core Benefits of MCP

Integrating MCP provides a structured way to extend the capabilities of the models you use in July. Here are the three

* **Standardization:** MCP aims to solve the "M x N" integration problem, where every model (M) needs a
unique connector for every tool (N). By adapting to a single standard, any compliant model can interface with any compliant tool.
* **Extensibility:** This allows you to augment your models with new abilities. For instance, an AI can be granted
access to search your local codebase, query a database, or interact with web APIs, all through the same protocol.
* **Flexibility:** Because the interface is standardized, you can swap out models or tools with minimal friction,
making your workflows more modular and adaptable over time.

> **Warning**
>
>   Please note that not all models that you can download and use, whether in July or other tools, may be good at
>   tool calling or compatible with MCP. Make sure that the model you choose is MCP-compliant before integrating
>   it into your workflows. This might be available in the model card or you may need to implement it yourself to
>   test the capabilities of the model.


> **Note**
>
>   To use MCP effectively, ensure your AI model supports tool calling capabilities:
>   - For cloud models (like Claude or GPT-4): Choose a model in July that includes **tools** capability. For built-in providers like Anthropic, July reads the provider's model capabilities automatically after you add your API key.
>   - For local models: turn on **Tools** for the model. Open the model's edit dialog under **Settings** > **Model Providers**; it lists the model's **Capabilities** (Tools, Vision, Audio and more)
>   - Check the model's documentation to confirm MCP compatibility


## Considerations and Risks

While powerful, MCP is an evolving standard, and its use requires careful consideration of the following points:

* **Security:** Granting a model access to external tools is a significant security consideration. A compromised
tool or a malicious prompt could potentially lead to unintended actions or data exposure. July's implementation
focuses on user-managed permissions to mitigate this risk — you must approve each tool call individually. Approval
panels appear **inline inside the tool card** in the chat, showing the exact arguments the model wants to pass
before you accept or deny. **Allow in thread** lasts until you close July; only **Always allow** is saved, and every
saved permission is listed under **Saved tool permissions** in **Settings** > **MCP Servers**, where you can revoke it. You can
also enable **Allow All MCP Tool Permissions** there to pre-approve all MCP tools.
* **Standard Maturity:** As a relatively new protocol, best practices or sensible defaults are still being
established. Users should be aware of potential issues like prompt injection, where an input could be crafted to
misuse a tool's capabilities.
* **Resource Management:** Active MCP connections may consume a portion of a model's context window, which could
affect performance (i.e., the more tools the model and the larger the context of the conversation has the longer
you will need to wait for a response). Efficient management of tools and their outputs is important.


## Add an MCP server

See [MCP servers](Desktop-Integrations-Mcp-Servers) for the steps. You need Node.js (for servers started with `npx`) or Python (for servers started with `uvx`) installed on your computer, depending on the server.

MCP servers are third-party programs. They run on your computer with your permissions, so install only servers you trust, and read what a tool wants to do before you approve it.

## Troubleshooting

- The MCP server won't connect even though I've already added it to my list of MCP Servers?
  - Make sure Node.js or Python (whichever the server needs) is installed
  - Make sure you typed the commands correctly in the MCP Server form
  - Make sure the model you are using has tools enabled
  - Restart July
- The open source model I picked won't use the MCPs I enabled.
  - Make sure the model you are using has tools enabled
  - Lots of open source models are not designed to use tools or simply don't work well with them, so you may need to try a different model
  - The model you have selected might be good at tool calling but not support images, which makes it unsuitable for tools that return screenshots
