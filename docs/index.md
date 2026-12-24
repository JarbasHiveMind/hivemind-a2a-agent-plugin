# hivemind-a2a-agent-plugin documentation
<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u)
see: ../README.md
-->

The plugin makes an A2A agent answer the clients of hivemind-core.

```mermaid
flowchart LR
    client[Client] -- utterance --> core[hivemind-core]
    core --> plugin[A2A agent plugin]
    plugin -- A2A over HTTP --> agent[External agent]
    agent -- answer --> plugin
    plugin -- speak --> client
```

## Quickstart

With the `agent_protocol` block of the [README](../README.md#quickstart):

```bash
uv pip install --prerelease=allow hivemind-core hivemind-a2a-agent-plugin
hivemind-core listen
```

To send a first question, add a client as the [README](../README.md#quickstart) shows. The log of `listen` names the plugin and the agent:

```text
Agent protocol: A2AAgentProtocol
A2AAgentProtocol: configured for A2A agent at http://127.0.0.1:9999
```

## Pages

| Page | What you get there |
| :--- | :--- |
| [Configuration](configuration.md) | the address of the agent, the settings and the security of the link |
| [Message flow](message-flow.md) | how questions reach the agent, how a conversation continues, and what a failure sounds like |
| [Access](access.md) | what a client may send |
| [Development](development.md) | tests and releases |
