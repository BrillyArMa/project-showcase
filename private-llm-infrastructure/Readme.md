# Private LLM Infrastructure

![Private LLM Infrastructure Picture](https://brillyarma.github.io/assets/img/Private-LLM-Deployment_RL.png) 

> A private AI setup at home. The models run on my own PC, and my phone and laptop reach them from anywhere over a private VPN. My personal data stays on my hardware, and testing doesn't cost anything per token.

| At a glance | Details |
| ----------- | ---------------------- |
| **Role:**   | AI Automation Engineer |
|**Period:**  | 2024-2026              | 
|**Type:**    | AI infrastructure      | 
|**Context:** | Personal project       |
|**Team:**    | Solo                   |

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale_VPN-242424?style=flat&logo=tailscale&logoColor=white) ![LM Studio](https://img.shields.io/badge/LM_Studio-555555?style=flat) ![LMSA](https://img.shields.io/badge/LMSA-555555?style=flat)

> 🔒 **Note:** Setup details such as addresses, ports and configuration are left out on purpose.

## Results

- **Roughly Rp60,000-83,000 a month (~US$3-5)** in electricity to keep the PC on, compared with roughly Rp700,000-950,000 (~US$40-50) in AI tokens for n8n testing alone. These are rough estimates, and they count electricity only, not the cost of the computer.
- **Testing with no limit.** I can develop and test n8n workflows on my own models as many times as I need, without watching a token bill.
- **A real project runs on it.** The WhatsApp booking bot for Cendana Music Studio runs on this setup.
- **Any device, anywhere.** A smartphone and a laptop without a GPU can both use the AI whenever they have an internet connection.
- **Fast enough to use every day.** On this hardware, the models I run respond quickly.

## The problem

I wanted to use AI with my own data without depending on each provider's data policy, and without paying a subscription. I also needed it on my smartphone and on a laptop with no GPU, not only at the one computer that runs the model.

## The solution

I run the models on my PC with LM Studio. My phone and laptop connect to it through a private VPN (Tailscale), and I use the LMSA app on the phone to chat with it. n8n runs on the same PC in Docker, and Cloudflare lets me reach it from my laptop, so I can work on workflows that use the AI without editing the project on the server directly.

The PC is a consumer machine with an RTX 4060 Ti (16 GB) and 128 GB of RAM, and it is on almost all the time. It carries the load for every other device, and a large UPS keeps it running through short power cuts, which are rare where it sits. The models I use are open ones such as Gemma 4 12B, Qwen 3.5 9B, Qwen 3.8 27B and Qwen 4 35B.

It already runs a real project: the WhatsApp booking bot for Cendana Music Studio runs on this setup.

**What it supports**

- **n8n:** the main reason for the whole setup. I build and test workflows on the private models before they go anywhere near a client.
- **OnlyOffice and ComfyUI:** supporting services that run alongside it.

## How it grew

| When              | What happened                                                                                      |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| 2024              | The first version. I could use the AI only while sitting at that computer.                         |
| 2025              | I started designing a way to reach it from a smartphone and a laptop, from anywhere with internet. |
| Late 2025 to 2026 | The system was finished, and I use it every day.                                                   |

## How it works

```mermaid
flowchart LR
    PH["Smartphone"] -->|"private VPN<br/>(Tailscale)"| LM
    LP["Laptop without a GPU"] -->|"private VPN<br/>(Tailscale)"| LM
    LP -->|"Cloudflare"| N
    subgraph PC["My PC: RTX 4060 Ti 16 GB, 128 GB RAM"]
        LM["LM Studio<br/>runs the AI model"]
        N["n8n in Docker"] -->|"asks the model"| LM
    end
```

## Key decisions

| Decision                                                  | Why                                                                                                                                                                                                                                                                       |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Run the model on my own PC**                            | My personal data stays on my own hardware, instead of depending on each provider's data policy.                                                                                                                                                                           |
| **Reach it through a private VPN**                        | The phone and the laptop connect to the PC through Tailscale, from anywhere there is internet.                                                                                                                                                                            |
| **One PC runs the model, the other devices just connect** | A smartphone and a laptop without a GPU can't run these models, but they don't need to.                                                                                                                                                                                   |
| **Private models first, a paid model only when needed**   | I test n8n workflows on my own models without limit. If a client project ever needs a paid model, I switch only for that project, once the workflow works. Today the Cendana bot runs on the local model, and a hosted AI service is only its backup for long power cuts. |

## Challenges and lessons

**Making a smaller model good enough.** I develop and test n8n workflows on models that are smaller than the paid ones. If a small model already gives good answers, a commercial model would do even better. So the real work is tuning the workflow until even the smaller model responds well.

**Using one PC from every device.** A smartphone and a laptop without a GPU can't run these models. I made the PC the one place where the model runs, and connected the other devices to it over a private VPN, with an app on the phone to talk to it. It took from 2024 to 2026 to get from a setup that only worked at the PC to one that works anywhere there is internet.

## Evidence

This is infrastructure that runs on my own network, so I show a diagram instead of screenshots. Diagrams and a walkthrough, without private details, can be shared on request.

## Where this fits

The same approach suits anyone who wants to try AI on their own data without sending it to a third party, and anyone who wants to test automations before paying per token.

## Need something similar?

I build web applications and automation workflows that fit how your team or business actually works. Available for remote freelance work (GMT+7).

📬 `brilly.arma@gmail.com`

🌐 [Portfolio website](https://brillyarma.github.io/) · [← Back to all projects](../README.md)
