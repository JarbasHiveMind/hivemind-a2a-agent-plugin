# Configuration
<!-- agent-hint
covers: the settings of the A2A agent
source: hivemind_a2a_agent_plugin/__init__.py:A2AAgentProtocol.__post_init__
generated: no
verify: python3 -c 'import re,json,pathlib;t=pathlib.Path("docs/configuration.md").read_text();[json.loads(b) for b in re.findall(r"^```json\n(.*?)^```",t,re.S|re.M)];[compile(b,"x","exec") for b in re.findall(r"^```python\n(.*?)^```",t,re.S|re.M)]' && grep -q 'a2a_agent' hivemind_a2a_agent_plugin/__init__.py
see: message-flow.md
-->

This page points the plugin at an agent.

## Example

The plugin registers as `hivemind-a2a-agent-plugin` in the `hivemind.agent.protocol` entry point group.

`~/.config/hivemind-core/server.json`:

```json
{
  "agent_protocol": {
    "module": "hivemind-a2a-agent-plugin",
    "hivemind-a2a-agent-plugin": {
      "agent_url": "http://127.0.0.1:9999",
      "timeout": 30,
      "streaming": true
    }
  }
}
```

| Key | Default | Effect |
| :--- | :--- | :--- |
| `agent_url` | none, required | base address of the agent, before `/.well-known/agent-card.json` |
| `auth_header` | none | the full value of the `Authorization` header, for example `Bearer <token>` |
| `timeout` | `60` | seconds to wait for each HTTP request |
| `streaming` | `false` | use `SendStreamingMessage`, so each piece that the agent sends is one `speak` |

The plugin also reads these keys from the OVOS configuration, under `hivemind.a2a_agent`. A key in `server.json` wins.

The plugin reads the agent card and uses the transport that it offers, with A2A 1.0 or 0.3.

An agent that [ovos-persona-server](https://github.com/OpenVoiceOS/ovos-persona-server) serves with `--a2a-base-url` also works here. Give that address as `agent_url`. [ovos-a2a-agent-plugin](https://github.com/OpenVoiceOS/ovos-a2a-agent-plugin) is the same kind of client for an OVOS persona.

## Security of the link

The plugin makes outbound HTTP connections only. A2A has no encryption of its own. Use an `https://` address when the agent is on another machine, and `auth_header` when the agent asks for a token.

---
[← Index](index.md) · [Home](index.md) · [Message flow →](message-flow.md)
