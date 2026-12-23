# AGENTS.md: hivemind-a2a-agent-plugin

An agent protocol of hivemind-core that answers with an external A2A agent.

## Map

- `hivemind_a2a_agent_plugin/__init__.py`: `A2AAgentProtocol` (utterances, `QUERY`, delivery to peers).
- `hivemind_a2a_agent_plugin/_client.py`: `A2AClient`, a blocking client on `a2a-sdk`.
- `tests/`: unit tests and `tests/a2a_agent.py`, a test agent.
- `tests/e2e/`: the plugin against the test agent, called directly (`test_e2e.py`) and in an in-process HiveMind topology (`test_hivescope_*.py`).
- `docs/`: start at `docs/index.md`.

## Set up and test

Use your own venv in the clone, never a shared one.

```bash
uv venv && uv pip install --prerelease=allow -e ".[test]"
.venv/bin/pytest tests/
```

## Rules

- `natural_language_query` always yields text, also on a failure, and ends with `None`.
- Never invent an A2A `contextId`. Keep the one that the agent assigns, for each session.
- A message whose `source` is a connected peer is a request. Never send it back.
- Do not add access control here. It belongs to hivemind-core and its policy plugins.
- Add no solver code.

## Contributions

- Open a draft pull request against `dev`. Use conventional commits, with `feat:` only for a capability that a user can see.
- Dependencies are floor pins in `pyproject.toml`, with no lock file and no install from git. `httpx` also has a cap below 1.0.
- Do not edit `version.py` or `CHANGELOG.md`.
- A regression test fails without the fix and passes with it.
- An agent opens every pull request and issue with a line that names its model and says that no person reviewed the text.
