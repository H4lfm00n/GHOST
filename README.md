# GHOST

Save this as **`bootstrap-ghost.sh`** on your DGX Spark (GB10) and run it with your repo URL (or run it with no arguments to initialize a fresh local repo). It clones the repo, branches safely for your coding agent, installs the Python 3.12 environment, writes the **`AGENTS.md`** guardrails, and configures **OpenCode** to talk to your local `vLLM` server.

### 1. `bootstrap-ghost.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

# Usage:
#   bash bootstrap-ghost.sh https://github.com/<you>/ghost.git
#   bash bootstrap-ghost.sh   (initializes a fresh local ./ghost repo)

REPO_URL="${1:-}"
PROJECT_DIR="${2:-ghost}"
BRANCH_NAME="agent/phase-0"

echo "==> [1/6] Cloning or initializing GHOST repo..."
if [[ -n "$REPO_URL" ]]; then
  if [[ -d "$PROJECT_DIR/.git" ]]; then
    echo "    Repo already exists at $PROJECT_DIR, pulling latest..."
    git -C "$PROJECT_DIR" fetch --all
  else
    git clone "$REPO_URL" "$PROJECT_DIR"
  fi
else
  mkdir -p "$PROJECT_DIR"
  if [[ ! -d "$PROJECT_DIR/.git" ]]; then
    git -C "$PROJECT_DIR" init -b main
  fi
fi

cd "$PROJECT_DIR"

# Create isolated agent branch so agents never push straight to main
if git show-ref --verify --quiet "refs/heads/$BRANCH_NAME"; then
  git checkout "$BRANCH_NAME"
else
  git checkout -b "$BRANCH_NAME"
fi

echo "==> [2/6] Scaffolding GHOST-0 directory structure..."
mkdir -p \
  ghost-cortex/src/core \
  ghost-cortex/src/modes \
  ghost-cortex/tests \
  ghost-relay \
  configs \
  scripts \
  runs

echo "==> [3/6] Setting up Python 3.12 environment (uv)..."
if ! command -v uv >/dev/null 2>&1; then
  curl -LsSf https://astral.sh/uv/install.sh | sh
  export PATH="$HOME/.local/bin:$PATH"
fi

uv venv --python 3.12 .venv
source .venv/bin/activate

uv pip install \
  fastapi "uvicorn[standard]" websockets aiortc \
  pydantic numpy scipy pytest pytest-asyncio httpx

echo "==> [4/6] Writing AGENTS.md (Hard Physics & SDK Guardrails)..."
cat <<'EOF' > AGENTS.md
# AGENTS.md — Project GHOST (DGX Spark GB10 + Displayless Ray-Ban Meta)

## Hardware & SDK Ground Truth (DO NOT VIOLATE)
1. **No Raw 5-Mic Array:** Meta DAT 1.0 exposes 16 kHz mono HFP or experimental in-band camera audio only. Never attempt acoustic TDOA direction-finding on stock glasses audio.
2. **Bluetooth HFP vs. A2DP Lock:** Never hold HFP mic and stereo A2DP open simultaneously. Stereo HRTF modes (`GHOST // Sonar`) must drop HFP to lock stereo A2DP.
3. **Battery Duty-Cycle Bound:** Continuous video drains glasses in ~30 min. Default camera capture to event-gated burst mode (<= 2.5% duty cycle) unless explicitly testing a burst window.
4. **GB10 Memory Discipline:** Local coding agent (`vllm-coder`) uses ~50% of 128 GB unified RAM. Keep unit tests lightweight with mocked frames/audio while `vllm-coder` is running; stop `vllm-coder` before full-stack live field runs.
5. **Immutable Verification Gates:** Never weaken latency, accuracy, or contract assertions in `ghost-cortex/tests/` to make a failing build pass.

## Workflow Rules
- Always work on branch `agent/<phase>`. Never commit directly to `main`.
- Keep context scoped to `plan.md` plus the 2–4 target files being edited.
- Run `source .venv/bin/activate && pytest ghost-cortex/tests -v` after every edit.
- Stop after 3 consecutive failed test attempts and report exact stderr logs.

## Phase 0 (GHOST-0) Exit Gate
- `ghost-cortex/src/core/server.py` exposes FastAPI + WebSocket/WebRTC ingest for burst JPEG frames, 16 kHz PCM audio, and IMU telemetry.
- Reflex ping (mocked frame/audio -> 2-bit earcon response) p95 <= 300 ms locally.
EOF

echo "==> [5/6] Writing OpenCode config & GB10 coder scripts..."
mkdir -p "$HOME/.config/opencode"
cat <<'EOF' > "$HOME/.config/opencode/opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "model": "vllm/nvidia/Qwen3.6-35B-A3B-NVFP4",
  "providers": {
    "vllm": {
      "settings": {
        "baseURL": "http://127.0.0.1:8000/v1"
      },
      "models": {
        "nvidia/Qwen3.6-35B-A3B-NVFP4": {
          "compatibility": {
            "reasoningField": "reasoning_content"
          }
        }
      }
    }
  }
}
EOF

cat <<'EOF' > scripts/start-coder.sh
#!/usr/bin/env bash
set -euo pipefail
docker rm -f vllm-coder 2>/dev/null || true
docker run -d --gpus all --ipc=host --name vllm-coder \
  -v "$HOME/.cache/huggingface:/root/.cache/huggingface" \
  -p 127.0.0.1:8000:8000 \
  vllm/vllm-openai:v0.34.0 \
  vllm serve nvidia/Qwen3.6-35B-A3B-NVFP4 \
    --host 127.0.0.1 --port 8000 \
    --tensor-parallel-size 1 \
    --quantization modelopt --kv-cache-dtype fp8 \
    --gpu-memory-utilization 0.5 --max-model-len 65536 \
    --reasoning-parser qwen3 --tool-call-parser qwen3_coder \
    --enable-auto-tool-choice \
    --speculative-config '{"method":"mtp","num_speculative_tokens":3}'
echo "vllm-coder starting on http://127.0.0.1:8000/v1"
EOF

cat <<'EOF' > scripts/stop-coder.sh
#!/usr/bin/env bash
set -euo pipefail
docker stop vllm-coder && echo "vllm-coder stopped. Full 128 GB unified RAM freed for live GHOST."
EOF

chmod +x scripts/start-coder.sh scripts/stop-coder.sh

echo "==> [6/6] Running environment sanity checks..."
uname -m
command -v nvidia-smi >/dev/null && nvidia-smi --query-gpu=name,memory.total --format=csv,noheader || true
python --version
echo ""
echo "Setup complete in: $(pwd) (branch: $BRANCH_NAME)"
echo "Next steps:"
echo "  1. Start local coder:  bash scripts/start-coder.sh"
echo "  2. Verify endpoint:    curl -s http://127.0.0.1:8000/v1/models"
echo "  3. Launch OpenCode:    tmux new -s ghost-coder && opencode"

```

---

### 2. How to Run It Over SSH

```bash
ssh gb10
chmod +x bootstrap-ghost.sh
bash bootstrap-ghost.sh https://github.com/<your-username>/ghost.git

```

Once `vllm-coder` is up and you launch `opencode` inside `tmux`, your agent will automatically read `AGENTS.md` and stay inside `agent/phase-0` without breaking your hardware constraints.

Want me to also generate the initial **`plan.md`** and immutable **`ghost-cortex/tests/test_phase0_gate.py`** so the agent has its first exact target to build against?
