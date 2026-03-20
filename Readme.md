# Selfhosted Assitents, via Docker Compose

Uses Open Web Ui and Docker Model Runner as Backend published via Cloudflare Tunnel

Models are configured via Docker Compose, f.e.:
``` 
models:
  qwen3.5_fast:
    model: hf.co/bartowski/qwen_qwen3.5-35b-a3b-gguf
    context_size: 131072
    runtime_flags:
      - "--temp"                # Temperature
      - "0.1"
      - "--top-k"               # Top-k sampling
      - "1"
      - "--reasoning-budget"    # Disable reasoning
      - "0"

```