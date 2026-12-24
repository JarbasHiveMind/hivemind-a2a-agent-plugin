# Development
<!-- agent-hint
covers: how to test the plugin and how releases are made
source: pyproject.toml, .github/workflows/
generated: no
verify: python3 -c 'import re,json,pathlib;t=pathlib.Path("docs/development.md").read_text();[json.loads(b) for b in re.findall(r"^```json\n(.*?)^```",t,re.S|re.M)];[compile(b,"x","exec") for b in re.findall(r"^```python\n(.*?)^```",t,re.S|re.M)]' && grep -q 'a2a-sdk' pyproject.toml && grep -q 'pytest tests/' docs/development.md
see: index.md
-->

This page is for a change to the plugin itself.

## Tests

```bash
git clone https://github.com/JarbasHiveMind/hivemind-a2a-agent-plugin
cd hivemind-a2a-agent-plugin
uv venv
uv pip install --prerelease=allow -e ".[test]"
.venv/bin/pytest tests/
```

The tests start a real `a2a-sdk` agent, `tests/a2a_agent.py`, in a subprocess. To try the plugin by hand, run `.venv/bin/python tests/a2a_agent.py 9999`. The text `ask`, `fail`, `slow 5 hello` or `remember lisbon` selects what it does.

## Branches and releases

Open a pull request against `dev`. A merge to `dev` publishes an alpha to PyPI and proposes the stable release. A merge that changes only documentation does neither. A merged pull request into `master` publishes a stable release. The workflows write `version.py`.

---
[← Access](access.md) · [Home](index.md)
