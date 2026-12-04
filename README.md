# Intelligent Process GUI

A PyQt6 desktop prototype that turns engineering drawing notes into a draft manufacturing process flow. It sends the notes to a local Ollama model and renders the generated Mermaid diagram in the app.

## Try the demo

Install [Ollama](https://ollama.com/) and make sure it is running at `localhost:11434`. Download the model and start the app from a Python environment.

```sh
ollama pull qwen2.5
git clone https://github.com/lizibai0319-sys/IntelligentProcess-GUI.git
cd IntelligentProcess-GUI
python -m pip install -r requirements.txt
python main.py
```

With the sample shaft description loaded, click **生成工艺流程（实时计算）** (Generate Process Flow). The log shows the request status, and the **动态工艺流程** tab displays the generated diagram. The sample covers material, heat treatment, tolerance, keyways, and a threaded feature.

## How it works

- [`main.py`](main.py) contains the PyQt6 window and a `QThread` worker that calls Ollama so the GUI stays responsive during generation.
- The worker prompts `qwen2.5` for Mermaid flowchart syntax. Qt WebEngine renders the result and the app writes progress messages to the log panel.
- The drawing picker currently logs the selected path. The flowchart demo uses built-in text. OCR and knowledge-graph generation are planned features.

Model inference runs locally. The diagram view loads Mermaid from jsDelivr.

## License

[MIT](LICENSE)
