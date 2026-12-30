# Hi, I'm Ludwik

I build AI agents and take them from prototype to production: tested, with clear limits, and with a human in control. I bring 20 years in financial technology, much of it working directly with customers.

More about me: [ludwik.ejsmont.dev](https://ludwik.ejsmont.dev)

## DeployDesk

An AI agent that answers billing questions for a made-up company. It searches the policies, looks up the customer's account and names its sources.

<a href="https://deploydesk.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/deploydesk-dark.png">
    <img width="600" src="images/deploydesk-light.png" alt="DeployDesk's loop: read the question, plan the next step, look up the account, search the policies, write a draft, check the result, then an answer or a handoff.">
  </picture>
</a>

**[Try the demo](https://deploydesk.dev)** (no login) · [Read the code](https://github.com/lejsmont/deploydesk) · [See the first release](https://github.com/lejsmont/deploydesk/releases/tag/v0.1.0)

What I put the most work into:

- **Testing.** I score it on the same 53 questions, and publish the results, good and bad.
- **Cost.** In a test, ten questions arrived at once, with a budget for two. Two ran, and eight were refused.
- **Control.** It never changes an account. A human approves or rejects each request.

## mermaid-c4

Architecture diagrams that stay readable in light and dark mode. It teaches AI coding agents how to draw them, then checks each one in a real browser.

[See the examples](https://github.com/lejsmont/mermaid-c4)

## How I work

I build with AI coding agents. I set the requirements, functional and non-functional. I also choose the technology stack, and the standards for coding, testing, evaluation and documentation. The agents build to them. I use more than one, such as Claude Code and Codex, to improve quality.

**Tools:** Python · FastAPI · LangGraph · RAG · LLM evaluation · MCP · PostgreSQL · Docker · Google Cloud
