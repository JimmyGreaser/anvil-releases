# Third party software in Anvil

Anvil ships the llama.cpp inference engine inside the app, so nothing has to be
installed separately. The licence text for each component is in
`Anvil.app/Contents/Resources/llama/licenses`, and in `src-tauri/llama/licenses`
after you run `npm run vendor`.

| Component | Files | Licence |
| --- | --- | --- |
| llama.cpp | `llama-server`, `libllama*.dylib`, `libmtmd*.dylib` | MIT |
| ggml | `libggml*.dylib`, `libggml-*.so` | MIT |
| OpenSSL 3 | `libssl.3.dylib`, `libcrypto.3.dylib` | Apache-2.0 |
| LLVM OpenMP | `libomp.dylib` | Apache-2.0 with LLVM exceptions |

The binaries are copied from the Homebrew builds on the machine that runs
`npm run vendor`, then their load paths are rewritten to stay inside the bundle.
Rerun `npm run vendor` after `brew upgrade llama.cpp` to ship a newer engine.

## Model weights

Anvil downloads GGUF files from Hugging Face on first launch. It does not
redistribute them. The Qwen models it offers are released by Alibaba Cloud under
Apache-2.0; the quantized builds come from the `ggml-org` and `unsloth`
repositories. Check the model card for the terms that apply to the file you
download.
