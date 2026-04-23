# Twilio Building

Repo-first BuildingHub package for Twilio communication workflows.

This building helps Vibe Research agents discover the setup requirements for Twilio SMS, WhatsApp, voice, Verify, and webhook handoff work. It is declarative metadata only: installing the building does not grant Twilio credentials, send messages, place calls, subscribe webhooks, or run helper code.

## What It Connects

- Twilio REST API for account, messaging, voice, and Verify workflows.
- Optional Twilio CLI profile or a reviewed connector/MCP owned outside BuildingHub.
- HTTPS webhook endpoints for inbound messages, status callbacks, and Verify events.
- Human-defined contact allowlists, spend limits, and explicit approval rules for outbound communication.

## Setup Expectations

1. Create a Twilio account and a least-privilege API key. Twilio documents API keys as the preferred production credential path.
2. Configure a sender: Twilio phone number, Messaging Service, WhatsApp sender, or Verify Service.
3. Configure inbound/status webhook URLs only after deciding which local or hosted service will receive Twilio callbacks.
4. Define allowed recipients, allowed channels, message/call approval rules, and cost guardrails before agents can act.
5. Install the BuildingHub entry in Agent Town after the setup has been reviewed.

## Safety Notes

- Never put `TWILIO_API_SECRET`, `TWILIO_AUTH_TOKEN`, webhook signing secrets, phone numbers, transcripts, or message bodies in the BuildingHub catalog.
- Prefer API keys over the primary Auth Token for automated access.
- Treat outbound SMS, WhatsApp, and voice calls as sensitive actions that require human approval unless a narrower workflow has already been authorized.
- Keep contact allowlists and spend limits close to the agent runtime or connector configuration.

## Source Files

- `buildinghub/building.json` is the source manifest submitted to BuildingHub.
- `assets/thumbnail.svg` is a lightweight catalog thumbnail.
- `docs/review-notes.md` records the review checklist for this initial version.

## Official Docs

- [Twilio Docs](https://www.twilio.com/docs)
- [Twilio API basics](https://www.twilio.com/docs/iam/api/)
- [Twilio API keys](https://www.twilio.com/docs/iam/api-keys)
- [Messages resource](https://www.twilio.com/docs/messaging/api/message-resource)
- [Call resource](https://www.twilio.com/docs/voice/api/call-resource)
- [Verify API](https://www.twilio.com/docs/verify/api)
- [Twilio CLI profiles](https://www.twilio.com/docs/twilio-cli/general-usage/profiles)
