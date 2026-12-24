# hivemind-a2a-agent-plugin
<!-- agent-hint
covers: what the plugin does, how to install it and one full round trip
source: hivemind_a2a_agent_plugin/__init__.py, pyproject.toml
generated: no
verify: python3 -c 'import re,json,pathlib;t=pathlib.Path("README.md").read_text();[json.loads(b) for b in re.findall(r"^```json\n(.*?)^```",t,re.S|re.M)];[compile(b,"x","exec") for b in re.findall(r"^```python\n(.*?)^```",t,re.S|re.M)]' && grep -q 'hivemind.agent.protocol' pyproject.toml
see: docs/index.md
-->

`hivemind-a2a-agent-plugin` plugs into [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) and answers for it: it sends each question of a client to an external agent that speaks the [Agent2Agent (A2A) protocol](https://a2a-protocol.org), and returns the answer to the client in `speak` messages.

## Install

```bash
uv pip install --prerelease=allow hivemind-core hivemind-a2a-agent-plugin
```

The plugin needs Python 3.10 or later. hivemind-core needs Python 3.11 or later, so use 3.11 or later for the two packages together.

## Quickstart

The repository has a test agent that echoes its input. Start it from a checkout of this repository:

```bash
uv pip install "a2a-sdk[http-server]" uvicorn
python tests/a2a_agent.py 9999 &
```

For your own agent, `agent_url` is the part of its address before `/.well-known/agent-card.json`. Select the plugin in `~/.config/hivemind-core/server.json`:

```json
{
  "agent_protocol": {
    "module": "hivemind-a2a-agent-plugin",
    "hivemind-a2a-agent-plugin": {
      "agent_url": "http://127.0.0.1:9999"
    }
  }
}
```

Add a client, save its identity, and start hivemind-core. `add-client` prints the access key and the password. The `--allow` options let the client send an utterance. `listen` keeps the terminal.

```bash
hivemind-core add-client --name kitchen \
    --allow recognizer_loop:utterance --allow ovos.utterance.handle
hivemind-client --app demo set-identity --key <access key> --password <password> \
    --host ws://127.0.0.1 --port 5678
hivemind-core listen
```

Save this as `ask.py`:

```python
import sys
import threading

from hivemind_bus_client.client import HiveMessageBusClient
from hivemind_bus_client.identity import NodeIdentity
from ovos_bus_client.message import Message

client = HiveMessageBusClient(identity=NodeIdentity(app_name="demo", shared_fallback=False))
done = threading.Event()
client.on_mycroft("speak", lambda m: print("speak:", m.data["utterance"]))
client.on_mycroft("ovos.utterance.handled", lambda m: done.set())
client.on_mycroft("hive.policy.denied", lambda m: (print("denied:", m.data["code"]), done.set()))
client.connect()
client.wait_for_handshake()
for text in sys.argv[1:]:
    done.clear()
    client.emit_mycroft(Message("recognizer_loop:utterance",
                                {"utterances": [text], "lang": "en-US"}))
    done.wait(30)
client.close()
```

Run it in a second terminal:

```console
$ python ask.py "remember lisbon" "recall"
speak: stored
speak: lisbon
```

The second answer shows that the two utterances are one A2A conversation. The script has its own identity, under `~/.config/hivemind/demo/`. The client also writes log lines, which are not shown.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Index](docs/index.md) | a short start and the reading order |
| [Configuration](docs/configuration.md) | the address of the agent, the settings and the security of the link |
| [Message flow](docs/message-flow.md) | how questions reach the agent, how a conversation continues, and what a failure sounds like |
| [Access](docs/access.md) | what a client may send |
| [Development](docs/development.md) | tests and releases |
| [HiveMind community docs: A2A server](https://jarbashivemind.github.io/HiveMind-community-docs/server/a2a-server/) | the plugin in a HiveMind setup |

## License

Apache 2.0. See [LICENSE](LICENSE).

## Credits

Developed by [TigreGótico](https://tigregotico.pt) for
[OpenVoiceOS](https://openvoiceos.org).

This project was funded through the [NGI0 Commons Fund](https://nlnet.nl/commonsfund),
a fund established by [NLnet](https://nlnet.nl) with financial support from the
European Commission's [Next Generation Internet](https://ngi.eu) programme, under
the aegis of [DG Communications Networks, Content and Technology](https://commission.europa.eu/about-european-commission/departments-and-executive-agencies/communications-networks-content-and-technology_en)
under grant agreement No [101135429](https://cordis.europa.eu/project/id/101135429).
