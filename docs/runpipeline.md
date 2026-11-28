# Run XFed on Gorina5

On your computer, connect through the university SSH gateway and forward the dashboard port:

```powershell
ssh -o ExitOnForwardFailure=yes -J ohassane@ssh1.ux.uis.no -L 127.0.0.1:8875:127.0.0.1:8765 ohassane@gorina5
```

On Gorina5, in that same terminal, start XFed using the existing `xfed` environment:

```bash
cd ~/git/xfed-policy-workflow-dataset
"$HOME/.conda/envs/xfed/bin/python" -m xfed.ui
```

Keep the terminal open and visit [http://127.0.0.1:8875](http://127.0.0.1:8875) in your local browser. The dashboard and Ollama run on Gorina5.

If this is the first run in that environment, install XFed from the repository directory with `"$HOME/.conda/envs/xfed/bin/python" -m pip install -e .` before starting it.
