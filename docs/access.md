# Access
<!-- agent-hint
covers: what a client may send to hivemind-core with an A2A agent
source: hivemind_a2a_agent_plugin/__init__.py
generated: no
verify: python3 -c 'import re,json,pathlib;t=pathlib.Path("docs/access.md").read_text();[json.loads(b) for b in re.findall(r"^```json\n(.*?)^```",t,re.S|re.M)];[compile(b,"x","exec") for b in re.findall(r"^```python\n(.*?)^```",t,re.S|re.M)]' && grep -q 'recognizer_loop:utterance' hivemind_a2a_agent_plugin/__init__.py
see: development.md
-->

This page sets what a client may ask.

A client may send only the message types that hivemind-core allows for it. A client that you add without `--allow` may send no type. An utterance has one of two types: `ovos.utterance.handle`, or the legacy `recognizer_loop:utterance`. `hivemind-client terminal` sends the legacy type. Allow both:

```bash
hivemind-core add-client --name kitchen \
    --allow recognizer_loop:utterance --allow ovos.utterance.handle
```

For a client that exists, give its id:

```bash
hivemind-core allow-msg ovos.utterance.handle recognizer_loop:utterance <client id>
```

hivemind-core denies a message type that the client may not send. The `ask.py` of the [README](../README.md#quickstart) then prints this line for each question:

```text
denied: acl_disallowed_type
```

A `QUERY` also needs the escalate permission, and a `CASCADE` needs the propagate permission. `add-client` gives a client both permissions. `hivemind-core blacklist-escalate` and `hivemind-core blacklist-propagate` remove them. hivemind-core closes the connection of a client that sends one of these without the permission.

What a client says goes to the external agent, with the language. The plugin does not send the name or the key of the client. The skill and intent block lists of a client have no effect on the agent.

---
[← Message flow](message-flow.md) · [Home](index.md) · [Development →](development.md)
