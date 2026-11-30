---
title: "ThingWorx 10.2.1: Giving AI Agents the Right Tools"
date: 2026-11-30
draft: false
tags: ["thingworx", "mcp", "ai-agents", "iot"]
summary: "What happened when I gave an AI agent a ThingWorx MCP server with guardrails, and what a missing chart property taught me."
---

![ThingWorx AI Coding Agent graphic with a robot next to a laptop showing a mashup JSON file](image.png)

In my [previous article]({{< relref "thingworx-json-source-control-for-ai-agents" >}}), I explored how JSON source control in ThingWorx 10.2.1 opens new opportunities for AI-assisted development, bringing practices such as linting, unit testing and code reviews into the agentic development process.

But service implementation is only one part of ThingWorx development. What about creating entities, defining data models or building entire dashboards?

Ask a general-purpose AI coding agent to build a ThingWorx mashup and things quickly become more complicated. While models are quite good at generating JavaScript, their knowledge of ThingWorx entities, widget configurations and platform-specific rules is limited.

So, instead of expecting the agent to know everything about ThingWorx, I started giving it tools that do.

## Extending agent capabilities with MCP

![Diagram of the remote and local MCP components used by the AI agent](diagram.svg)

I've been experimenting with a custom MCP implementation for ThingWorx. The idea is to give coding agents access to platform-specific development operations through two complementary components:

- **Remote MCP** – implemented directly in ThingWorx 10.2.1 using the `FactoryMCP` namespace. It exposes operations such as creating Things, ThingShapes and DataShapes, defining properties and discovering existing entities.
- **Local MCP** – a set of tools responsible for working with JSON source files, implementing services, running linting and unit tests, managing deployments and building mashups.

Combining these two components allows the agent to work with both the platform itself and its source code representation.

More importantly, it allows me to introduce a structured development process rather than leaving the implementation entirely up to the agent.

## Bringing development practices into agentic workflows

Giving an agent access to tools is one thing. Defining how it should use them is another.

As part of my implementation, I've introduced a set of instructions that require the agent to:

- Use dedicated tools for platform and entity operations.
- Run linting and unit tests before deploying service implementations.
- Perform a deployment dry run and review proposed changes.
- Report missing capabilities instead of trying to work around them.

These are not particularly new concepts in software engineering. What makes them interesting is how we can apply them to AI agents working with a platform like ThingWorx.

The last point turned out to be especially important during one of my experiments.

## When the agent couldn't finish a mashup

![Screenshot of the agent explaining which MCP capabilities it needs to configure the chart fields](agent_screenshot.png)

While experimenting with mashup generation, I asked an agent to implement a dashboard containing a line chart.

The agent reported that it couldn't complete the implementation because the `add_widget` tool rejected two properties: `XAxisField` and `DataField`.

Having worked with ThingWorx mashups, I knew these properties existed. So why was the tool rejecting them?

My MCP implementation uses a widget catalog generated directly from a running ThingWorx instance. This catalog allows tools to validate widget properties and bindings before applying changes.

It turned out that my catalog generator only included bindable properties. However, the two chart properties are field selectors that depend on the chart's `Data` binding. They are configurable but not bindable themselves.

The generator was missing an entire category of widget properties.

Fixing the problem required a one-line change and regenerating the catalog. The newly discovered properties became available for configuration while remaining protected against invalid binding operations.

What I found particularly interesting was not the bug itself, but how it was discovered.

The validation mechanism correctly rejected an unsupported operation, and the agent followed its instructions, stopped and reported the limitation instead of attempting to bypass it.

The agent's inability to complete the task helped me improve the tooling.

## What makes an agent reliable?

This experiment reinforced a few principles that I believe are important when building agentic development workflows:

- **Platform awareness** – generate metadata from the actual platform rather than relying on the model's knowledge.
- **Validation** – give agents meaningful feedback when an operation violates platform rules.
- **Quality gates** – apply the same engineering practices we expect from developers.
- **Controlled execution** – validate changes against disposable development environments.

An agent that recognizes its limitations can be more valuable than one that always finds a way to produce a result.

## What's next?

My next step is to expand mashup development capabilities and make the remote MCP available as a reusable ThingWorx extension.

With JSON source control, MCP and automated validation, we now have several important building blocks for agentic ThingWorx development.

I'm particularly interested in exploring how far we can take this approach – from implementing individual services and creating entities to building complete ThingWorx applications through AI-assisted development workflows.

The challenge is no longer just whether an AI agent can generate a ThingWorx application, but whether we can make the development process repeatable, testable and reliable.
