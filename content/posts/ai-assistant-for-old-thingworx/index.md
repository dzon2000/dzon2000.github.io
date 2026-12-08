---
title: "Bringing AI assistants to older ThingWorx versions"
date: 2026-12-08
draft: false
tags: ["thingworx", "ai-agents"]
summary: "ThingWorx 10.2.1 introduces native Agentic AI capabilities, but many manufacturing customers still run older platform versions. This article shows a custom AI assistant working on ThingWorx 9.7.5, combining existing chat components with configurable Agents, Skills and Tools to interact with industrial data."
---

![Bringing AI assistants to older ThingWorx versions, with an AI chat assistant running on ThingWorx 9.7.5](cover.png)

ThingWorx 10.2.1 brings new opportunities for integrating AI agents into industrial applications. With ThingWorx Agentic AI, we can build context-aware assistants that interact with industrial data and execute platform services.

But what about customers who are still running ThingWorx 9.7.5 or earlier?

In manufacturing, platform upgrades are rarely driven by the availability of a single feature. Existing integrations, custom extensions, production dependencies and validation requirements all need to be considered.

This got me thinking: could I bring some of these AI capabilities to older ThingWorx installations without requiring a platform upgrade?

I decided to build a proof of concept directly on ThingWorx 9.7.5, combining existing platform capabilities with concepts commonly used in modern agentic applications – Agents, Skills and Tools.

## Starting with the user interface

My first discovery was quite surprising. The PTC Web Component SDK already includes components designed for conversational interfaces:

- `ptcs-chat-panel` – conversation interface with a pluggable chatbot adapter.
- `ptcs-chat-history` – conversation history and navigation.
- `ptcs-chat-bubble` – individual chat messages.

Instead of building a completely new chat interface, I could reuse these components and package them as a ThingWorx widget.

This allowed me to focus on the more interesting part of the implementation – what happens behind the chatbot and how it interacts with the industrial environment.

## Building an agent, not just a chatbot

Rather than connecting a chat widget directly to an LLM, I wanted to build a reusable architecture inspired by modern agentic systems.

I introduced three separate concepts:

- **Agents** – defining responsibilities, instructions and available capabilities.
- **Skills** – providing reusable domain knowledge and instructions.
- **Tools** – exposing explicitly configured ThingWorx services that an agent can execute.

The entire configuration is managed on the ThingWorx side. The frontend handles user interactions, while backend services manage agent execution, prompt screening, tool invocation and conversation history.

I also introduced a model provider adapter. This separates the agent implementation from the underlying LLM provider, keeping model configuration and credentials on the server.

For this experiment, I used LiteLLM with an OpenAI-compatible API.

![Architecture diagram showing a chat UI connected to ThingWorx 9.7.5 agents, skills and tools, LiteLLM, and an LLM provider](diagram.svg)

## Giving the agent access to industrial data

To demonstrate the concept, I created an agent called Bob and configured a tool that allows it to discover machines registered in ThingWorx.

I started with a question unrelated to its responsibilities:

*Can you generate me a Python code for Hello World?*

Bob redirected me to topics within its configured scope. I then asked:

*So what Machines do we have on the shopfloor?*

This time, Bob called the configured ThingWorx service and returned two machines registered on the DemoFactory shop floor: `Demo.A2APoCMachine` and `Machine03`.

![Bob redirects a Python Hello World request to the agent's configured scope, then answers a shop-floor question with Demo.A2APoCMachine and Machine03](screenshot.png)

The tool execution evidence was also stored alongside the conversation, providing traceability between the agent's response and the data it retrieved.

It might seem like a simple example, but the same architecture could be extended to more interesting industrial use cases:

- Investigating machine anomalies.
- Analyzing historical telemetry.
- Explaining production KPIs.
- Supporting operators with troubleshooting instructions.
- Providing maintenance recommendations based on machine conditions.

The important part is that the agent does not need unrestricted access to the platform. Its capabilities are defined by the tools we explicitly expose.

## The challenges of building on existing platforms

Interestingly, most of the technical challenges I encountered were not directly related to AI.

They were related to JSON serialization, service invocation, provider-specific API behavior and differences in how messages are handled across ThingWorx services.

For example, passing an empty parameter object to a ThingWorx service without input parameters caused the tool execution to fail. Another issue appeared when ThingWorx omitted a null field required by the model provider's message format.

These are familiar software integration challenges. Introducing AI does not eliminate them.

Reliable AI applications still require good software engineering practices, well-defined interfaces, validation and proper error handling.

## Do we really need to upgrade to introduce AI?

The proof of concept works on ThingWorx 9.7.5. It provides a chat widget embedded in a ThingWorx Mashup, backed by configurable Agents, Skills and Tools that can interact with industrial data.

There is still work to be done before production deployment, particularly around operator-level permissions, security and agent reliability.

The goal is not to recreate the entire ThingWorx Agentic AI offering. It is to explore how customers running existing ThingWorx installations could start benefiting from AI without making a platform upgrade an immediate prerequisite.

For manufacturing companies, where software platforms often have lifecycles measured in years, this opens an interesting path towards AI adoption.

Sometimes innovation does not require replacing the technology we already have. It requires finding new ways to build on top of it.
