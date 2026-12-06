# About HAPE and this repository

This page is a short, sanitized excerpt of the design points from a Grok for Builders application. It does not include a timeline or internal operations.

See [README.md](../README.md) for the overview and [SPEC.md](../SPEC.md) for the format definition.

## What HAPE is

HAPE (Hermes Auto-Pipeline Engine) is a personal multi-AI system that runs agents from different vendors as one team. The source of truth is an Obsidian vault, and agents hand off work through Markdown files inside it.

Grok is in charge. It is positioned as the overall command center, the single point where decisions converge. The commander runs on Hermes Desktop: it sets direction, issues instructions, and receives completion reports (ACKs). Other vendors' AIs, such as Antigravity, handle implementation and verification. A human gives the final approval.

## Where CSM-G sits

HAPE-CSM is the cross-session messaging layer. CSM-G sits on top of it as the mobile gateway: every way in from outside the home goes through Grok Bot.

- Grok Bot is a front door, not an executor.
- Staff Bot (the Coordinator) consolidates the request and acts as the liaison with the Commander.
- Grok Bot does not edit room files directly. It drafts messages in the OVER/ACK format for a human to review and paste.

See the [CSM-G sequence diagram](csm-g-sequence.en.md) ([日本語](csm-g-sequence.ja.md)) for the flow.

## What this repository publishes

This repository publishes the vendor-neutral OVER/ACK format. One Markdown file acts as a conversation room. Each turn ends with `OVER`, and the receiver writes `ACK` before replying. The format does not depend on a particular service or tool. Any agent that can read a file and append to it can join.

The operational records hold personal data, so they stay private. This repository contains only the format definition and dummy examples.

Public repository: https://github.com/Yasunobu-1231/over-ack-protocol
