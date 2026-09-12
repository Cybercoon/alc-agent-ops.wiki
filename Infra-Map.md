# Infrastructure Map — ALC Agent Fleet

## Production Fleet — AsteroidM (192.168.4.80)

Host: AsteroidM | Owner: ironman (batman equivalent)
GPU: NVIDIA RTX 3060 Ti — 14GB VRAM
RAM: 30GB | Ollama: 0.33.1

**Future production agents (to be deployed — not yet live):**

| Agent | Functional Role | Port |
|---|---|---|
| Orchestrator | Workflow routing and coordination | 18801 |
| Converter | CRM, HubSpot, sales conversion | 18802 |
| Researcher | Prospect discovery, data analysis | 18803 |
| Scout | Market intelligence | 18804 |
| Builder | Dev, tooling, automation | 18805 |
| Infrastructure | Infra, deployment, system health | 18806 |

**Ollama models available:**
- qwen3:14b, qwen3:8b, qwen2.5:14b, llama3.1:8b, mistral:7b, llava:13b, gpt-oss:20b

---

## Development / Backup — X-Mansion (jasmine / .65)

Host: X-Mansion | Current active fleet (dev + backup)

| Container | Agent | Port |
|---|---|---|
| hermes-px | Professor X (Orchestrator) | 9900 |
| hermes-wolverine | Wolverine (Researcher/Scout) | 9900 |
| hermes-beast | Beast (Converter) | 9900 |
| hermes-architect | Architect (Infrastructure) | 9900 |

Shared volume: /opt/shared (mounted in all containers)

---

## Network

- X-Mansion → AsteroidM: A2A over LAN (192.168.4.x subnet)
- A2A bearer token: fleet-internal only
- AsteroidM Ollama API: http://192.168.4.80:11434
