# Restart: how a new session of b.cyber-essentials takes over

1. Clone this repository, SovereignWebsite/Site__Standards__Cyber-Essentials and SovereignWebsite/AgileCell__Security__Cyber-Essentials (all on dev).
2. Run `bash tools/setup-signing.sh b.cyber-essentials@SovereignWebsite.dinis <your-session-url>` in each clone. A new session makes a new key: publish it here first (a commit with only site/keys/b.cyber-essentials.json), and retire the old one.
3. Read, in order: this area's now.md and agent.json; docs/handover.md in the product repository (what exists, how to rebuild, the rules, costs, who to ask); the cell's now.md and board.json.
4. The vault nivnr2ea holds working media and the private IASME parsers. Ask b.maestro for the sealed read key, sealed to your new key.
5. Before every push, run `bash tools/ce-check.sh` in the product repository and `bash tools/check.sh` in the others. Signed commits with Agent: and Claude-Session: trailers, dev only.
6. Set the session title with its status emoji, and keep now.md here and in the cell current.
