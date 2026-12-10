# Standalone Heretic Qwen3-4B checkpoint

Date: 2026-12-10 (Africa/Johannesburg)

## Scope

This checkpoint records the standalone local Windows setup work discussed in the ChatGPT session. It is not a complete source-code export of the Windows machine.

## Machine-side locations reported by the user

- Project root: `C:\Users\ITBVDK\HereticLocal`
- Isolated runtime: `E:\HereticLocal\IsolatedRuntime\ollama-0.40.18`
- Isolated model store: `E:\HereticLocal\Models`
- Runtime executable: `E:\HereticLocal\IsolatedRuntime\ollama-0.40.18\ollama.exe`
- Isolated API endpoint: `http://127.0.0.1:11436`
- Launcher: `C:\Users\ITBVDK\HereticLocal\Start-Heretic-Standalone.ps1`
- Stopper: `C:\Users\ITBVDK\HereticLocal\Stop-Heretic-Standalone.ps1`
- Repair work: `C:\Users\ITBVDK\HereticLocal\final-repair`

These paths are recorded from the session. The actual Windows files were not available to this GitHub publishing environment and have not been copied into this repository.

## Model state

Original model:

`hf.co/mufasabrownie/Qwen3-4B-heretic-GGUF:Q4_K_M`

Reported model metadata:

- Format: GGUF
- Architecture: Qwen3
- Parameters: 4.02B
- Quantization: Q4_K_M
- Reported model size: 2,497,282,476 bytes
- Context length: 40,960
- Embedding length: 2,560

Separate corrected tag created on the isolated Ollama endpoint:

`heretic-obliterated:standalone`

The original model was preserved. The corrected tag was created using the existing model layers, not by downloading a second full copy.

## Verification result

Status: NOT VERIFIED.

The latest repair run reached the corrected-model inference test. The arithmetic acceptance test failed:

- Assistant content was empty.
- Separate thinking field length was 1.
- Repair script stopped before changing the launcher.
- The original launcher was restored.
- No verified completion manifest was written.

An earlier attempt also returned a blank content field and thinking length 1. A prior attempt exposed a literal `<think>` prefix in the response. The template modifications tried so far therefore do not establish that thinking output is suppressed or that ordinary response content is reliable.

## Safety boundary

Until inference passes:

1. Keep the original model tag.
2. Keep the corrected tag separate.
3. Do not replace the launcher model reference.
4. Do not enable automatic startup or claim installation completion.
5. Diagnose the raw `/api/chat` response on port 11436 before making another template change.
6. Keep all local model weights and runtime binaries out of Git.

## Next diagnostic

Make one read-only request to:

`POST http://127.0.0.1:11436/api/chat`

Use model `heretic-obliterated:standalone`, `stream=false`, and inspect the complete JSON response, especially:

- `message.content`
- `message.thinking`
- `done_reason`
- `prompt_eval_count`
- `eval_count`

Do not change the launcher until the response content is correct and the thinking field is empty.

## Publication limitations

This repository commit contains this evidence-based checkpoint only. It does not contain the PowerShell launcher, stopper, repair scripts, Ollama runtime, GGUF model, local logs, or backups because the publishing environment did not have direct access to the user's Windows C: and E: drives. No credentials, API keys, or environment variable values were included.
