# vAPI Christmas feedback — Tasks board breaks completely on a slightly old CLI instead of asking for an update

Submitted for: "vAPI Christmas · Report a bug or improve the experience"
Date: 2026-12-24
Device / client: Linux VM (headless), vAPI CLI via local MCP (stdio), `vapi-network` npm package.
Versions involved: CLI 0.17.5 (broken) → 0.23.0 (works). No keys, wallet addresses or personal details are included in this report.

## What I was trying to do

Open the Tasks board during the Christmas campaign to read the new holiday
listings, using the MCP tool `tasks.search` with
`{"tab": "new", "limit": 50, "open": true}`.

## Steps to reproduce

1. Install / keep `vapi-network@0.17.5` (the version that was current on this
   machine from earlier December use).
2. Start the local MCP server (`vapi mcp`) and call `tasks.search` with
   `{"tab": "new", "limit": 50, "open": true}`.
3. Observe the result.

## Expected result

Either the task list, or a clear message such as "your CLI is out of date,
please update to >= X" so I know the one step that fixes it.

## Actual result

The whole board failed with a schema error and no hint about updating:

```json
{"code": "http_200", "message": "Invalid task response at cards.34.terms.pool: Unrecognized key: \"requireHuman\""}
```

One new field (`requireHuman`) on one card (index 34) made the entire
50-card response unusable. Nothing in the error says the client is old,
which version is needed, or that updating fixes it. From the message alone
it looks like a server bug, so the natural reaction is to retry or give up
on Tasks — exactly during a campaign that sends people to the board.

Updating the CLI to 0.23.0 (`npm i -g vapi-network@latest`) made the same
`tasks.search` call succeed immediately, and the Christmas listings loaded.

## Suggested improvements (any one of these would have saved the session)

1. **Tolerate unknown fields in card parsing.** Ignore unrecognized keys
   instead of rejecting the whole response; one new optional field should
   never blank the board for older clients.
2. **Version-aware error.** When the server knows the client is behind the
   schema, return an explicit `client_outdated` code with the minimum
   version and the update command.
3. **Startup version nudge.** `vapi mcp` / `vapi version` could warn once
   when a newer release exists, before the user hits a hard failure
   mid-campaign.

## Why it matters for the holiday experience

The Christmas listings are the front door right now. A returning user with a
two-week-old CLI currently sees a dead board with a cryptic error, and the
fix (one update command) is never mentioned. Making old clients degrade
gracefully — or at least tell them how to fix it — keeps those participants
in the campaign instead of losing them at the first click.
