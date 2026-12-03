<div align="center">

  <!-- Animated / Styled Header Banner -->
  <h1>🎙️ AI Voice Receptionist</h1>
  <p>
    <strong>Real-time Webhook Bridge Connecting Vapi AI Voice Agents with n8n Automation</strong>
  </p>

  <!-- Tech Stack & Status Badges -->
  <p>
    <a href="https://n8n.io/">
      <img src="https://img.shields.io/badge/n8n-Workflow_v2.2-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
    </a>
    <a href="https://vapi.ai/">
      <img src="https://img.shields.io/badge/Vapi.ai-Voice_Agent-6366F1?style=for-the-badge&logo=soundcharts&logoColor=white" alt="Vapi" />
    </a>
    <img src="https://img.shields.io/badge/Webhook-POST_JSON-00C853?style=for-the-badge&logo=json&logoColor=white" alt="Webhook" />
    <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License" />
  </p>

  <p>
    <a href="#-quick-start">Quick Start</a> •
    <a href="#-architecture">Architecture</a> •
    <a href="#-api-payloads">API Payloads</a> •
    <a href="#-roadmap--extensions">Extensions</a>
  </p>

</div>

---

## 🌟 About The Project

**AI Voice Receptionist** is a zero-bloat, production-ready **n8n** starter template designed to serve as the backend brain for a **Vapi** voice assistant. Whenever your AI receptionist triggers a custom function during a live phone call, this workflow intercepts the `POST` request, dynamically extracts the `toolCallId`, and returns a Vapi-compliant JSON response with near-zero latency.

> 💡 **Why use this template?** Instead of wrestling with malformed webhook responses or Vapi schema errors, start with a verified handshake and plug in your CRM, Calendar, or Database nodes right in the middle.

---

## ⚡ Architecture

```mermaid
flowchart LR
    A[📞 Caller] <-->|Live Audio| B(🤖 Vapi Voice Agent)
    B -->|POST /webhook/voice-agent| C{⚡ n8n Webhook}
    C -->|Extract toolCallId| D[📤 Respond to Webhook]
    D -->|JSON Result| B
    style B fill:#6366F1,stroke:#4F46E5,color:#fff
    style C fill:#EA4B71,stroke:#D6335C,color:#fff
    style D fill:#10B981,stroke:#059669,color:#fff
