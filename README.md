# NodeMT5 SDK

> Official MetaTrader 5 Node.js & TypeScript SDK for algorithmic trading and market data streaming.

[![Docs](https://img.shields.io/badge/docs-NodeMT5-blue.svg)](https://metarpc.github.io/NodeMT5/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

📄 **Full Documentation**: [https://metarpc.github.io/NodeMT5/](https://metarpc.github.io/NodeMT5/)

**Test a connected demo terminal.** [Read the account summary with Node.js over REST](https://mrpc.pro/sdks/node?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_en&platform=mt5#request). [Preview the Node.js REST request](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22mt5--javascript%22) without credentials, or run it on your server with your API key and MT5 terminal ID. [Compare broker server latency](https://mrpc.pro/broker-ping?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_en) from Germany and Singapore.

In VS Code, use the [MetaTrader documentation MCP server](https://github.com/MetaRPC/MetaRPC/tree/main/docs-mcp#vs-code) to compare `GET /SymbolInfoTick` in MT5 with `GET /Quote` in MT4 offline. To check a connected demo terminal, use the [read-only Node.js snippet](https://github.com/MetaRPC/MetaRPC/tree/main/editor) `mrpc-mt5`.

[Check five sample quotes in JavaScript](https://www.typescriptlang.org/play?filetype=js#src=%2F%2F%20MetaRPC%20%7C%20Synthetic%20quotes%20in%20integer%20points%2C%20times%20in%20ms.%20No%20account%20needed.%0Afunction%20check%28bid%2C%20ask%2C%20ageMs%29%20%7B%0A%20%20%20%20if%20%28ageMs%20%3C%200%29%20return%20%22future%22%3B%0A%20%20%20%20if%20%28ageMs%20%3E%202000%29%20return%20%22stale%22%3B%0A%20%20%20%20if%20%28ask%20%3C%20bid%29%20return%20%22crossed%22%3B%0A%20%20%20%20return%20%22spread%3D%22%20%2B%20%28ask%20-%20bid%29%3B%0A%7D%0A%0Afor%20%28const%20%5Bbid%2C%20ask%2C%20time%5D%20of%20%5B%0A%20%20%20%20%5B108420%2C%20108432%2C%209800%5D%2C%20%5B108420%2C%20108432%2C%207999%5D%2C%0A%20%20%20%20%5B108432%2C%20108420%2C%209900%5D%2C%20%5B108420%2C%20108432%2C%2010001%5D%2C%0A%20%20%20%20%5B108420%2C%20108420%2C%208000%5D%2C%0A%5D%29%20%7B%0A%20%20%20%20console.log%28check%28bid%2C%20ask%2C%2010000%20-%20time%29%29%3B%0A%7D%0A) in TypeScript Playground. See how a stale MT5 tick differs from a crossed quote. Use synthetic data only. [Local code and 16 language guides](https://github.com/MetaRPC/MetaRPC/tree/main/quote-check). [Check a live MT5 tick with OnSymbolTick](docs/MT5Account/7.%20Streaming_Methods/OnSymbolTick.md).

<details>
<summary>Read-only guide in 16 languages</summary>

[English](https://mrpc.pro/sdks/node?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_en&platform=mt5#request) · [Русский](https://mrpc.pro/sdks/node?lang=ru&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_ru&platform=mt5#request) · [中文](https://mrpc.pro/sdks/node?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_zh&platform=mt5#request) · [日本語](https://mrpc.pro/sdks/node?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_ja&platform=mt5#request) · [한국어](https://mrpc.pro/sdks/node?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_ko&platform=mt5#request) · [Español](https://mrpc.pro/sdks/node?lang=es&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_es&platform=mt5#request) · [हिन्दी](https://mrpc.pro/sdks/node?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_hi&platform=mt5#request) · [Français](https://mrpc.pro/sdks/node?lang=fr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_fr&platform=mt5#request) · [العربية](https://mrpc.pro/sdks/node?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_ar&platform=mt5#request) · [Português](https://mrpc.pro/sdks/node?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_pt&platform=mt5#request) · [ไทย](https://mrpc.pro/sdks/node?lang=th&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_th&platform=mt5#request) · [বাংলা](https://mrpc.pro/sdks/node?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_bn&platform=mt5#request) · [اردو](https://mrpc.pro/sdks/node?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_ur&platform=mt5#request) · [Tiếng Việt](https://mrpc.pro/sdks/node?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_vi&platform=mt5#request) · [Türkçe](https://mrpc.pro/sdks/node?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_tr&platform=mt5#request) · [Bahasa Indonesia](https://mrpc.pro/sdks/node?lang=id&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=nodemt5_id&platform=mt5#request)

</details>

---

## 📦 Installation

```bash
npm install github:MetaRPC/NodeMT5
```

The package is installed from this repository (it is not published to the npm registry); it is named `@metarpc/nodemt5`, so `require('@metarpc/nodemt5')` works as usual. The generated gRPC stubs are under `@metarpc/nodemt5/package/`.

---

## 🏃 How to Run Examples

**Why does copying 0.03 lots at 1.5× fail on a 0.01 step?** Run a TypeScript check without credentials or orders. [English](docs/All_Guides/SDK_Ecosystem.md) · [Español](docs/All_Guides/SDK_Ecosystem.es.md) · [日本語](docs/All_Guides/SDK_Ecosystem.ja.md) · [Português do Brasil](docs/All_Guides/SDK_Ecosystem.pt-BR.md)

**Is a missing list the same as an empty list?** In the [offline Node-RED flow in 16 languages](https://github.com/MetaRPC/MetaRPC/tree/main/node-red), compare the two MT5 REST samples. The complete reply has two positions and zero pending orders. The incomplete reply goes to the warning output. Both run locally without credentials.

Clone the repository and run the quickstart example out-of-the-box:

```bash
git clone https://github.com/MetaRPC/NodeMT5.git
cd NodeMT5
npm install
```

`quickstart.js` connects with your terminal **login / password / server**, so set
`MT5_LOGIN` and `MT5_PASSWORD` (`MT5_SERVER` defaults to `MetaQuotes-Demo`). The MetaRPC
**API key** is optional — omit it and the SDK uses the built-in `TRIAL` key.

```bash
# 1. Minimal run (TRIAL API key, demo server):
MT5_LOGIN=5057947437 MT5_PASSWORD=your_password node examples/quickstart.js

# 2. Pass your MetaRPC API key as an argument:
MT5_LOGIN=5057947437 MT5_PASSWORD=your_password node examples/quickstart.js your_api_key_here

# 3. Or supply the API key via the MRPC_API_KEY environment variable:
export MRPC_API_KEY="your_api_key_here"
MT5_LOGIN=5057947437 MT5_PASSWORD=your_password node examples/quickstart.js
```

> **Windows PowerShell:** set variables first, then run —
> `$env:MT5_LOGIN="5057947437"; $env:MT5_PASSWORD="your_password"; node examples/quickstart.js`
> (Windows CMD uses `set MT5_LOGIN=5057947437`).

The committed `src/*.js` are checked in, so no build step is required; run `npm run build`
only after editing the TypeScript sources.

---

## 🔑 API Key & Authentication

Connecting to MetaRPC production endpoints (`mt5.mrpc.pro:443`) requires an API key:

1. **Sign Up**: Create an account for free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=nodemt5_en).
2. **Get your API Key**: Your personal API key appears automatically in the MetaRPC Portal dashboard at [https://mrpc.pro/my](https://mrpc.pro/my) under **API Keys** — just copy it (the key itself is free).
3. **Configure Connection**: Pass your API key / token along with the server address (`mt5.mrpc.pro:443`) in your connection settings.

---

## 🆔 Automatic Account ID & Authentication

MetaRPC endpoints route calls using a terminal session identifier (`id`):
- When connecting via `Connect` / `ConnectEx`, the server automatically generates and returns a session GUID (`terminalInstanceGuid`).
- The SDK automatically captures this session ID and attaches both the `id` and `APIKey` headers on all subsequent calls (`AccountSummary`, `OrderSend`, streaming, etc.) — no manual `GetId` or `curl` calls required.
- Pass your API key directly to the Account/Client constructor or via the `MRPC_API_KEY` environment variable.

## 🌐 Production Endpoints

| Environment | Host | Port | Protocol |
| :--- | :--- | :--- | :--- |
| **Production** | `mt5.mrpc.pro` | `443` | TLS / gRPC |
| **Direct API UI (Swagger)** | `https://mt5.mrpc.pro/apiui` | `443` | HTTPS |
| **Portal Dashboard** | `https://mrpc.pro/my` | `443` | HTTPS |
| **Registration / API Key** | `https://mrpc.pro/signup` | `443` | HTTPS |

---

## 📄 Documentation & Guides

Explore comprehensive documentation at [https://metarpc.github.io/NodeMT5/](https://metarpc.github.io/NodeMT5/):
- 🚀 **Quick Start & First Project**
- 🔑 **Authentication & API Keys**
- 📡 **Live Market Data & gRPC Streaming**
- 💼 **Account Management & Order Execution**
- 📊 **Return Codes & Error Handling Reference**
