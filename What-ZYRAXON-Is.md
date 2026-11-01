<div align="center">

# What ZYRAXON Is

### Not a chatbot. Not an autocomplete box. An engine.

</div>

---

## The idea

You hand ZYRAXON a task — *"fix this bug"*, *"build this feature"*, *"verify this
data"* — and it starts working on its own.

It **plans**. It breaks the job into small steps. For each step it picks the most
appropriate tool out of a library of hundreds. It **runs** the step. And when
something breaks, it does not stop — it **diagnoses** the cause, resolves it, and
runs the step again.

You get the finished result.

---

## 📊 What is in the box

Every number below is counted from the source tree, not estimated.

| | Count | |
|---|---:|---|
| **Tools** | 888+ | each one registered with a required tier |
| **MCP integrations** | 8,200+ | every app probed by hand before being listed |
| **Agent modes** | 11 | from scoped exploration to full autonomy |
| **Tool categories** | 67 | aircraft, marine, finance, medical, robotics, and more |
| **Bundled local MCP servers** | 4 | ship with the app, nothing to install |

---

## 🔑 Tiers

Tier is a property of the tool, recorded in one place, so what a given account can
call is answerable without reading the whole registry.

| Tier | Tools | Unlocks |
|:--|--:|---|
| `free` | 186 | Read, write, patch, bash, grep, glob, search, plan, MCP, memory |
| `pro` | 317 | Browser control, document tooling, media analysis |
| `max` | 324 | Knowledge graph, causal reasoning, simulation |
| `ultra` | 61 | OMNI-KERNEL, autonomous and self-extending operation |

Each tier is **cumulative**, so unlocking one grants every tier beneath it.

| Unlock | Cumulative tools | New at this tier |
|:--|--:|--:|
| `free` | 186 | 186 |
| `free + pro` | 503 | 317 |
| `free + pro + max` | 827 | 324 |
| `free + pro + max + ultra` | 888+ | 61 |

The tier map is the single source of truth. The runtime injects a little more on
top of it — the built-in, session, preview, desktop, UI-button, ULTRA and OMNI
tools — which is why every count reads **888+**.

---

## 🧠 One agent that does everything

This is the point of the project: **one install covers the whole job.**

The same binary that writes your code also runs your shell, drives your browser,
signs in to the apps you already use, controls vehicles and machines, talks to
hardware, and streams your screen — with no second tool to buy and no integration
to wire up by hand.

---

## ⚡ What makes it different

### It breaks the API limit
Most agents are bound to an API. Whatever the API exposes is all they can do.
ZYRAXON is not. If the API cannot do it, ZYRAXON opens the real application in the
**Preview panel** and works through the interface the way a person would.

### It scales sideways
The larger the job, the wider it spreads the work. It can run **hundreds of
sub-agents in parallel**, then verify every one of their results itself before
assembling the final output. One person on your side; the work of a hundred.

### It heals itself
A failed step is a diagnosis, not a dead end. If a tool is missing, ZYRAXON
searches for it, installs it, and writes a new one when it has to.

### It remembers
Every session is persisted, so a machine restart never loses your work. The next
run picks up from exactly where it stopped.

### It is provider-agnostic
Bring your own model, or use ours. The engine is designed to sit above the model,
not inside it.

### It finds its own integrations
It runs MCP Connect itself — it finds the verified apps, connects them, and
finishes the job. Full automation, no terminal required.

---

## 🏗️ Architecture

ZYRAXON is built as one engine with several surfaces on top of it:

| Surface | What it is |
|:--|:--|
| **Core** | The AI engine and the server |
| **Node sidecar** | The runtime that carries out tool calls |
| **Web UI** | The interface you talk to |
| **Desktop** | The Electron shell for Windows, macOS and Linux |
| **CLI** | The same engine, driven from the terminal |
| **MCP Hub** | Hundreds of integrations, in one place |

All of them share one session store — which is why a conversation can move between
them, and why **[export and import](Session-Export-and-Import)** works at all.

---

<div align="center">

[**← Home**](Home) · [**The Founder's Story**](The-Founders-Story) · [**Export and Import →**](Session-Export-and-Import)

</div>
