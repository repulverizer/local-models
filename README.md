# local-models 
This repository contains a collection of modelfiles in use by ollama to produce tweaked local models

## Usage

Create and update a `Modelfile.usage` file, and then use ollame to create the modified model.  You'll need to have already downloaded the source model local.  Here's an example:


```bash
ollama pull qwen3.6:27b-q4_K_M
ollama create qwen3.6-vscode -f Modelfile.vscode
```

