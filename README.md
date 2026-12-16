# openclaw-imessage-starter

A minimal [OpenClaw](https://openclaw.ai) agent that texts you on iMessage. No Mac required.

Fork this, drop in a [Claw Messenger](https://clawmessenger.com) API key, run `openclaw start`, and your agent is texting over iMessage.

## What this gives you

- A working OpenClaw config pre-wired to the [`@emotion-machine/claw-messenger`](https://www.npmjs.com/package/@emotion-machine/claw-messenger) channel plugin
- An iMessage-enabled agent that receives texts, calls your tools, and replies as blue bubble
- RCS + SMS fallback for non-iPhone recipients, automatic
- Tapback support, typing indicators, group-chat capability

## Quickstart

```bash
# 1. Clone
git clone https://github.com/tin-computer/openclaw-imessage-starter
cd openclaw-imessage-starter

# 2. Install OpenClaw and the Claw Messenger plugin
npm install -g openclaw
openclaw plugins install npm:@emotion-machine/claw-messenger

# 3. Configure
cp .env.example .env
# edit .env: paste your Claw Messenger API key + the phone number you want to text from

# 4. Run
openclaw start
```

Send your agent a text from your registered phone. It replies.

## Get a Claw Messenger API key

1. Sign up at [clawmessenger.com](https://clawmessenger.com) (7-day trial, card required)
2. From the dashboard, copy your API key (`cm_live_...`)
3. Register the phone number(s) that should be able to message your agent
4. Paste the key into `.env`

Plans start at $5 a month for 250 messages and 1 registered number. All plans and limits are on [clawmessenger.com/plans-and-limits](https://www.clawmessenger.com/plans-and-limits). Agencies that serve several clients can use the [agency tier](https://www.clawmessenger.com/agency).

## Configuration

The full config lives in [`openclaw.json`](./openclaw.json). The relevant part:

```json
{
  "channels": {
    "claw-messenger": {
      "enabled": true,
      "apiKey": "${CLAW_MESSENGER_API_KEY}",
      "serverUrl": "wss://claw-messenger.onrender.com",
      "preferredService": "iMessage",
      "dmPolicy": "allowlist",
      "allowFrom": ["${ALLOWED_PHONE_NUMBER}"]
    }
  }
}
```

- `preferredService`: `iMessage` for blue bubble, `RCS` for Android-priority, `SMS` for plain text messages
- `dmPolicy`: `allowlist` (only the numbers you list can text your agent) is the safest default
- `allowFrom`: phone numbers in E.164 (e.g., `+15555551234`) that are allowed to message your agent

For DM security policies, group chat handling, and tapback configuration see the [plugin docs](https://clawmessenger.com/docs).

## Want Android-first?

If your users live on Android, fork [openclaw-android-text-starter](https://github.com/tin-computer/openclaw-android-text-starter) instead. Same shape, `preferredService: "RCS"`, automatic SMS fallback.

## License

MIT. Fork freely.

## Issues + questions

- Bugs: [github.com/tin-computer/openclaw-imessage-starter/issues](https://github.com/tin-computer/openclaw-imessage-starter/issues)
- Other: hello@emotionmachine.ai
