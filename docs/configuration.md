# Configuration
<!-- agent-hint
covers: the settings of the A2A agent
source: hivemind_a2a_agent_plugin/__init__.py, hivemind_a2a_agent_plugin/_client.py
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
| `timeout` | `60` | HTTP timeout in seconds |
| `streaming` | `false` | use `SendStreamingMessage` when the agent card allows it, so each piece of text that the agent sends is one `speak` |

The plugin also reads these keys from the OVOS configuration, under `hivemind.a2a_agent`. A key in `server.json` wins.

## The agent

The plugin speaks the JSON-RPC binding of A2A, version 1.0 or 0.3. The agent card must offer that binding. The plugin sends each message to the URL that the agent card gives, not to `agent_url`. The host of hivemind-core must reach that URL.

[ovos-persona-server](https://github.com/OpenVoiceOS/ovos-persona-server) with its `a2a` extra is such an agent. Start it with `--a2a-base-url http://<host>:8337/a2a`, and give the same URL as `agent_url`. [ovos-a2a-agent-plugin](https://github.com/OpenVoiceOS/ovos-a2a-agent-plugin) is the same kind of client for an OVOS persona.

## Security of the link

The plugin makes outbound HTTP connections only. An `http://` link is not encrypted. Use an `https://` address when the agent is on another machine. Set `auth_header` when the agent asks for a token. The plugin sends that header with the request for the card and with each message.

---
[Home](index.md) · [Message flow →](message-flow.md)
