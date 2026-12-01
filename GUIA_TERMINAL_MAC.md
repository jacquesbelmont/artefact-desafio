# Local setup on macOS (VS Code)

Open the repository root in VS Code and use its integrated terminal. For the full cross-platform instructions, see [Quick start](README.md#quick-start).

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp -n .env.example .env
```

Edit the local `.env` file and configure your own Groq or Gemini API key. Leave the unused key blank. Never share or commit API credentials.

Run offline tests and start the CLI:

```bash
python -m pytest -q
python main.py
```

Try the Portuguese prompts in the [README](README.md#quick-start) or [English demo walkthrough](DEMO.md). Type `/exit` to quit.

Run live demonstrations only if you have configured a provider and accept any associated API charges:

```bash
python test_atendimento.py
python teste_hibrido.py
```

Before committing any changes, review `git status` and ensure `.env`, `.venv/` and `.local/` are ignored. The historical challenge context, engineering decisions and original validation results are preserved in [TECHNICAL_REPORT.md](TECHNICAL_REPORT.md). This is a portfolio maintenance guide, not instructions for changing a submitted assessment.
