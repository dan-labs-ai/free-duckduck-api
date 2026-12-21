# Candidate lanes for DeepSeek V4.1 Flash

Snapshot: **2026-12-19**, from
<https://mvalentsev.github.io/awesome-free-ai-coding/models/deepseek-v4.1-flash>
(last probe 2026-12-17) and the vendor pages it cites. Verify before adding;
free tiers rotate in days.

## Live and verified by this router

| Lane | Base URL | Callable id | Verified | Notes |
|---|---|---|---|---|
| `zro` | `https://zro.moonmath.ai/v1` | `deepseek-v4.1-flash` | 200 on 2026-12-19 | MoonMath Free plan, recurring daily allowance, amount unpublished. EU gateway; free-tier request bodies may be retained. |
| `yeta` | `https://platform.yeta.ai/v1` | `deepseek-v4.1-flash` | 200 on 2026-12-19 | Metered: $0.08 input / $0.35 output per Mtok. Not free — last free choice before paid-only. |
| `opencode-free` | `http://127.0.0.1:4187/v1` | `subq-savant-1.4-free` | 200 on 2026-12-19 | Local proxy the user already runs; text-only, strips tool-call markup. |
| `dani-free` | `http://127.0.0.1:4190/v1` | `auto` | 200 on 2026-12-19 | Local router with its own backend order. |

## Free, needs a key (disabled in `lanes.json` until then)

| Provider | Base URL | Callable id | Stated limits | Gate |
|---|---|---|---|---|
| Alibaba Cloud Model Studio (DashScope intl) | `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` | `deepseek-v4.1-flash` | 1,000,000 tokens once per account per model; valid 90 days; Singapore region | No card. Account info must be completed; enable **Free Quota Only** per model or usage bills pay-as-you-go. |
| Token Harbor | `https://tokenharbor.ai/v1` | `deepseek-v4.1-flash:free` | Rolling 7-day value allowance (unpublished); 60 rpm / 1800 rph per account; 4 MB request cap | No card. `:free` routes must be enabled in the dashboard. Permanent free routes require data sharing for diagnostics. |
| BeatAPI | `https://api.beatapi.io/v1` | `deepseek-v4.1-flash-free` | **1 request/minute** per account before any top-up; 10 rpm after | No card. Filler only, never a primary. |
| AMD Radeon Cloud Token Factory (1017) | `https://developer.amd.com.cn/radeon/api/v1` | `DeepSeek-V4.1-Flash` | Daily points allowance per account, resets 00:00 Beijing; ~20 rpm | China-site AMD AI Developer Program account; email/phone verification; some accounts need approval. |

## Dead as of this snapshot — do not re-add without a fresh probe

| Provider | Observed | Meaning |
|---|---|---|
| `apinex` (`api.apinex.bond/v1`) | HTTP 402 `billing_error`: "Top up at least $7 in total to unlock 25M free tokens daily for life" | Paid gate; the free tier was never unlocked for this account |
| `milionseek` (`100milionseek.top/v1`) | HTTP 403 `permission_error`: "Free access needs a linked GitHub or Telegram account" | Identity link is a user action; do not perform it for them |

## Tool-only offers (no endpoint to paste)

- **opencode** — the `opencode Zen` gateway zero-prices a rotating model set
  inside OpenCode itself (`DeepSeek V4.1 Flash 1214 Free`). No API base URL.
  Reachable indirectly through `opencode-free` if that proxy is configured.
- **Freebuff** — ad-funded coding agent with a daily hour allowance
  (DeepSeek V4.1 Flash: 15 h of a 30 h/day allowance in listed countries).
  No API endpoint; CLI sign-in only.

## Discovery sources, ranked

1. `https://raw.githubusercontent.com/mvalentsev/awesome-free-ai-coding/main/registry.yaml`
   — machine-readable registry behind the probe-updated site; diff it weekly.
2. `https://mvalentsev.github.io/awesome-free-ai-coding/models/deepseek-v4.1-flash-1017/`
   — the 1017 snapshot page (Freebuff, AMD).
3. `https://orcarouter.ai/models/deepseek/deepseek-v4.1-flash-1214-free`,
   `https://llmperks.com/deepseek/deepseek-v4-1-flash`,
   `https://freellmapi.link/models/deepseek` — catalogs for discovery only.

## The floor: self-hosted weights

DeepSeek V4.1 Flash ships MIT-licensed open weights. A local lane
(`http://127.0.0.1:11434/v1` via Ollama, or vLLM/SGLang) is the only lane that
cannot be revoked. Add it as the last priority:

```bash
duck add --name local --base http://127.0.0.1:11434/v1 \
  --model deepseek-v4.1-flash --auth none --priority 90
```

Quality and speed then depend on the machine, not on a vendor's goodwill.
