# GenLayer Toolkit

Minimal CLI toolkit for installing and running a GenLayer full node.

---

## Features

- Bootstrap GenLayer node + genvm
- Interactive configuration (RPC, WSS, consensus, LLM provider)
- Reuse existing config (no repeated prompts)
- Docker-based node management
- Simple terminal UI (gum)
- All logic in a single `toolkit.sh` (procedures, no external scripts)

---

## Installation

```bash
bash toolkit_install.sh genlayer-toolkit
cd ~/genlayer-toolkit
./toolkit.sh
```


## Menu Structure

### Main
- Install
- Stack
- Check configuration
- Exit

### Install
- Install full node
- Bootstrap workspace only
- Configure existing workspace

### Stack
- Start webdriver
- Start node
- Start full stack
- Stop full stack
- Restart node stack
- Follow node logs

---

## Install Flow

**Install → Install full node**

Sequence:
1. Bootstrap workspace  
2. Configure node  
3. Validate config  
4. Start webdriver  
5. Start node  

---

## Configuration

**Files:**
```bash
genlayer/
├── .env
└── configs/node/config.yaml
```

**Required:**
- HTTP RPC URL  
- WSS RPC URL  
- Consensus address (0x...)  
- Genesis block  
- LLM provider + API key  

---

## Commands

**Start node**
```bash
docker compose --profile node up -d
```

### Start full stack

```bash
docker compose --profile node --profile monitoring up -d
```

### Stop stack
```bash
docker compose --profile node --profile monitoring down
```
Restart node
```bash
docker compose --profile node restart
```
### Logs
```bash
docker compose --profile node logs -f
```

## Precheck

**Run:**

Check configuration

**Result:**

PRECHECK: OK

## Errors:

- missing RPC / WSS
- invalid consensus address
- missing LLM key

## Notes
- Webdriver must run before node
- Paths in .env are absolute
- Only full node mode supported
- Docker required

## Structure
- toolkit.sh — main CLI (all logic)
- examples/ — templates
- docs/ — minimal docs

  <img width="1868" height="501" alt="image" src="https://github.com/user-attachments/assets/2bf03199-27bd-402d-9aa4-1dabbd265362" />

  <img width="1876" height="825" alt="image" src="https://github.com/user-attachments/assets/1b59dad7-8ed4-4d7e-a15d-6b7e2a5c3389" />


