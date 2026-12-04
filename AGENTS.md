# AGENTS.md

rules: see the bootstrap block below.

Project knowledge lives in the seer knowledge base (migrated from
DECISIONS.md 2026-12-04): call MCP `seer_search` BEFORE work (goals tagged
`src:jump`), distill decisions/fixes via MCP `seer_save` after.

## VDS admin contract (non-negotiable)

- No excess requests — batch work into minimal sessions; never explore
  beyond the task; sshpass is BANNED; stop and ask the owner on any anomaly.
- Binary transfers must use keys, never expect/PTY.
- The jump private key never enters this repo or any log — safe only.

## SEER BOOTSTRAP (know retired 2026-12-04)

rules: knowledge lives in the seer KB — remote MCP {type: http, url: https://seer.twc1.net/mcp,
headers: {Authorization: "Bearer <PRJ_MCP_TOKEN>"}}. On a new machine register that server, then
seer_search "know: agent rules" for the full cross-project rules. Hard rules if seer is unreachable:
env names UPPER_SNAKE_CASE only; never commit unless the owner asks in that message; "-d;" in a
commit message DEPLOYS (owner's decision only); features live in feat (consumers vendor only the
loader); seer transport errors are transient DNS — retry 3x before concluding anything.
