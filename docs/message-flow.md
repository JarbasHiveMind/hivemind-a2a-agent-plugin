# Message flow
<!-- agent-hint
covers: how questions reach the agent, how a conversation continues and what a failure sounds like
source: hivemind_a2a_agent_plugin/__init__.py, hivemind_a2a_agent_plugin/_client.py
generated: no
verify: python3 -c 'import re,json,pathlib;t=pathlib.Path("docs/message-flow.md").read_text();[json.loads(b) for b in re.findall(r"^```json\n(.*?)^```",t,re.S|re.M)];[compile(b,"x","exec") for b in re.findall(r"^```python\n(.*?)^```",t,re.S|re.M)]' && grep -q 'natural_language_query' hivemind_a2a_agent_plugin/__init__.py
see: access.md
-->

This page follows a question from a client to the agent and back.

## Two ways to ask

| The client sends | Answer | A2A conversation |
| :--- | :--- | :--- |
| `BUS` `recognizer_loop:utterance` or `ovos.utterance.handle` | `speak` messages, then `ovos.utterance.handled` | one for each session of the client |
| `QUERY` or `CASCADE` | `speak` chunks, then `hive.query.complete` | a different one each time |

The plugin never invents an A2A `contextId`. The agent assigns it, and the plugin sends it with the later utterances of the same session. It keeps the 1024 sessions that were used last. A `QUERY` has no session id.

Utterances of one session are sent in the order of arrival. Different sessions run in parallel, at most 16 at a time. A blank utterance is not sent to the agent.

Save this as `query.py`, next to the `ask.py` of the [README](../README.md#quickstart):

```python
import sys
import threading
import uuid

from hivemind_bus_client.client import HiveMessageBusClient
from hivemind_bus_client.identity import NodeIdentity
from hivemind_bus_client.message import HiveMessage, HiveMessageType
from ovos_bus_client.message import Message

client = HiveMessageBusClient(identity=NodeIdentity(app_name="demo", shared_fallback=False))
done = threading.Event()


def on_query(message):
    payload = message.payload
    while isinstance(payload, HiveMessage):
        payload = payload.payload
    if payload.msg_type == "speak":
        print("speak:", payload.data["utterance"])
    elif payload.msg_type in ("hive.query.complete", "hive.query.timeout"):
        print(payload.msg_type, payload.data.get("error", ""))
        done.set()


client.on(HiveMessageType.QUERY, on_query)
client.connect()
client.wait_for_handshake()
question = Message("recognizer_loop:utterance", {"utterances": [sys.argv[1]], "lang": "en-US"})
client.emit(HiveMessage(HiveMessageType.QUERY,
                        payload=HiveMessage(HiveMessageType.BUS, payload=question),
                        metadata={"query_id": str(uuid.uuid4())}))
done.wait(30)
client.close()
```

```console
$ python query.py "what is the capital of portugal"
speak: echo[5c710499-8d0a-4f1b-a84f-a3db4e789bd1]: what is the capital of portugal
hive.query.complete 
```

The test agent puts the `contextId` in its answer.

## What is sent and received

| HiveMind | A2A |
| :--- | :--- |
| the utterance | one message with one text part, role `ROLE_USER` |
| the language | `{"lang": ...}` in the message metadata |
| agent message, task artifacts, artifact updates | the text of `speak` |
| task status message, when there is no other text | the text of `speak` |
| task state `FAILED`, `REJECTED` or `CANCELED` | an error sentence |

## An agent that asks a question back

A task can stop in `TASK_STATE_INPUT_REQUIRED` or `TASK_STATE_AUTH_REQUIRED`. The client hears the question. The next utterance of the same session continues that task. After a `QUERY`, the next `QUERY` starts another conversation, so the agent does not get the answer in context.

## Failures

The plugin answers a failure with a sentence. A `QUERY` with such an answer is complete, not declined, so the node does not pass it upstream.

| Situation | Sentence |
| :--- | :--- |
| task failed | `Error contacting A2A agent: A2A task ended in TASK_STATE_FAILED: backend exploded` |
| slower than `timeout` | `Error contacting A2A agent: Client Request timed out` |
| no `agent_url` | `A2A agent not configured — no agent_url set.` |
| agent card not readable, first question after start | `Error validating A2A agent at <agent_url>: could not fetch or parse its agent card (...)` |
| agent not reachable, later questions | `Error contacting A2A agent: Network communication error fetching agent card from ...` |

A wrong path in `agent_url` gives the `Error validating` sentence with `HTTP 404`.

---
[← Configuration](configuration.md) · [Home](index.md) · [Access →](access.md)
