# Personal AI Agent — Deployment & Operations Notes

Hi, I'm Junyi Liu, a first-year Artificial Intelligence student at Ningbo University of Technology, China. This repository documents how I deploy and operate my own self-hosted personal AI agent, and what I've learned keeping it running around the clock.

## What I run

I operate a customized deployment of [Hermes Agent](https://github.com/PLFENG/hermes-agent), an open-source personal AI agent framework, connected to a Telegram bot as its main interface. The agent runs as a long-lived gateway service, so I can talk to it from my phone anytime, anywhere.

## Architecture

- **Agent framework**: customized Hermes Agent deployment (my own fork/configuration, maintained independently)
- **Interface**: Telegram bot, restricted to a whitelist containing only me
- **Model layer**: DeepSeek models via API — I benchmarked a larger model against a faster one and chose speed for everyday use, because latency is what users actually feel
- **Process management**: systemd service for the gateway
- **Self-healing**: a watchdog checks the service every minute and automatically reinstalls/restarts it if it disappears

## Lessons learned the hard way

1. **Reliability is the product.** A personal agent that is offline when you need it is worse than no agent. Most of my work has been on failure detection and automatic recovery, not features.
2. **Hosts die without warning.** My cloud VM has been replaced multiple times, taking the service down for hours. The fix was not a better server — it was a watchdog that rebuilds the service automatically when the machine comes back.
3. **Session recovery matters.** When a process dies mid-task, the session can get stuck in an unknown state and block queued input. Knowing how to detect and safely discard a corrupted session is essential.
4. **Speed beats raw power for daily use.** I tried a stronger, slower model and switched back to a faster one. For an assistant you message all day, response time is a feature.
5. **Secrets stay out of the repo.** API keys live only in a local `.env` file with restricted permissions — never in code, never in commits.

## Why I do this

I attended Grok Bot Meetup Ningbo in December 2026, where around a thousand people showed up to talk about personal AI agents. It confirmed what I already believed: agents that live in your messaging apps and act on your behalf are where AI becomes truly useful. I'm also a member of my university's AI Interest Group, and I want to help more students go from chatting with AI to building with it.

## Roadmap

- [ ] Migrate the gateway to an always-on host for true 24/7 availability
- [ ] Add structured long-term memory with user-controlled privacy boundaries
- [ ] Document a beginner-friendly setup guide for students in my AI Interest Group
- [ ] Host a hands-on workshop: "Build Your First Personal AI Agent in 90 Minutes"
