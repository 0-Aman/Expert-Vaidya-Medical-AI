# Expert Vaidya — Local Medical-AI Research Demo

An experimental local-language-model project exploring Ayurveda and modern clinical references. The repository includes an Ollama launcher, a model configuration, a training/retrieval notebook, and test screenshots. It is an educational research project, not a medical device or source of medical advice.

## Architecture

```mermaid
flowchart LR
  User[Local user] --> Ollama[Ollama runtime]
  Ollama --> Model[Published quantized model]
  Model --> Prompt[System prompt and response format]
  Notebook[Training_Pipeline.ipynb] --> FineTune[QLoRA fine-tuning experiment]
  Notebook --> Retrieval[FAISS retrieval experiment]
  Knowledge[Reference documents] --> Retrieval
  Retrieval --> Notebook
```

The one-click Windows script downloads the published model from Ollama and starts a local chat. The notebook documents separate fine-tuning and retrieval experiments; those notebook stages are not automatically run by the launcher.

## Quick start on Windows

1. Install [Ollama](https://ollama.com) and ensure the `ollama` command is available in PowerShell or Command Prompt.
2. Run `Install_and_Run.bat`, or run the commands directly:

   ```powershell
   ollama pull tejaas6/expert-vaidya
   ollama run tejaas6/expert-vaidya
   ```

3. Type `/bye` to exit the Ollama chat.

## Build from the local Modelfile

`Modelfile` expects `Expert_Vaidya_Q4_K_M.gguf` in the same directory. That model file is not tracked in this repository. If you have obtained the compatible file from an authorized source, create and run a local model with:

```powershell
ollama create expert-vaidya-local -f Modelfile
ollama run expert-vaidya-local
```

## Training notebook

`Training_Pipeline.ipynb` documents Unsloth/QLoRA fine-tuning, FAISS-based retrieval, and quantization/export experiments. It expects a compatible GPU-backed notebook environment and external datasets/model resources; follow the notebook's setup cells and do not assume it is reproducible on CPU-only hardware.

## Safety, privacy, and limitations

- Do not use the model to diagnose, treat, or make medication decisions. Consult a licensed clinician; seek emergency care for urgent symptoms.
- The prompt and sample evaluations do not establish clinical accuracy, safety, or freedom from hallucinations.
- Running Ollama locally avoids sending prompts to a hosted chat API, but the training notebook may download third-party models and datasets.
- Never commit API tokens or other credentials to notebooks. Use a notebook secret store/environment variables and rotate any credential that has been committed.