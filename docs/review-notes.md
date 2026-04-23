# Review Notes

## Version 0.1.0

- Package type: repo-first BuildingHub manifest.
- Trust lane: manifest-only.
- External code: none in this repository.
- Credentials: names only; no secrets or local account data.
- Sensitive actions: outbound messages, WhatsApp sends, voice calls, and Verify attempts require a connector-side allowlist, spend/rate guardrail, and human approval policy.
- Source docs checked: Twilio API basics, API keys, Messages resource, Call resource, Verify API, Messaging webhooks, and CLI profiles.

## Reviewer Checklist

- Confirm the manifest stays declarative and does not include install scripts or executable snippets.
- Confirm all outbound communication paths mention approvals and allowlists.
- Confirm the package repo URL, thumbnail URL, and BuildingHub snapshot match the submitted version.
- Confirm no phone numbers, message bodies, credentials, webhook secrets, recordings, or transcripts are committed.
