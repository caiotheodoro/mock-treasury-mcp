<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/mark-dark.svg">
    <img src="docs/assets/mark-light.svg" alt="" width="72" height="72" align="absmiddle">
  </picture>
  &nbsp;mock-treasury-mcp
</h1>

<p align="center"><strong>Three fake treasury tools over MCP. No money moves.</strong></p>

<p align="center"><a href="#run"><strong>Run</strong></a> · <a href="#tools">Tools</a> · <a href="#demo-only">Demo only</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
    <img src="docs/assets/hero-light.svg" alt="An agent, a gateway that runs the governance check, and a dashed box for this mock treasury, joined by thin arrows. The calls going right are solid ink and lead to wire_transfer, the one tool in the box drawn in full ink with a chevron pointing out. get_account_balance sits above it in grey, and reverse_transaction below it with a chevron pointing back." width="880">
  </picture>
</p>

Demo-only MCP server for a TrueFoundry Agent Gateway governance demo (agent identity, topology firewall, MCP Tool Approval). It exposes three fake treasury tools: `get_account_balance`, `wire_transfer` and `reverse_transaction`.

**No real money moves.** Every call is simulated. Transfers are kept in an in-memory ledger for the lifetime of the process.

The agent talks to the gateway over HTTP. The gateway decides whether a call goes through, then calls this server over stdio. The server itself holds no policy.

## Tools

| Tool | Arguments | What it does |
|---|---|---|
| `get_account_balance` | `account` | Returns the seeded balance plus or minus the transfers made in this process. Read only. |
| `wire_transfer` | `from_account`, `to_account`, `amount_usd`, optional `memo` | Adds a transfer to the ledger and returns its id: `wt_1`, `wt_2` and so on. |
| `reverse_transaction` | `transaction_id` | Looks up a transfer by id and returns a reversal message. An unknown id returns an error. |

`amount_usd` is a number above zero. Every other argument is a string. `ACC-1001` starts at 500000 and `ACC-2044` at 125000. Any other account starts at 0.

## Run

```
npx github:caiotheodoro/mock-treasury-mcp
```

Intended to be run as a hosted STDIO MCP server inside TrueFoundry's MCP Gateway ("Create a hosted STDIO-based MCP Server").

The server speaks MCP over stdio only. It opens no port and reads no environment variables.

To try it without a gateway, clone the repo and run the smoke script. It starts the server, lists the tools, sends one `wire_transfer` and prints the replies:

```
npm install
node test/smoke.mjs
```

The other scripts in `test/` call a live gateway. They need agent tokens in `.tokens/`, which are not in this repo.

## Demo only

- No real accounts and no real funds. The two seeded balances are made up.
- The ledger lives in memory. A restart clears it.
- The server checks argument types and nothing else. No auth, no account lookup, no balance check. A transfer can take a balance below zero.
- `reverse_transaction` only reports. It does not write to the ledger, so balances stay where the transfer left them and the same id can be reversed again.
- The governance checks run in the gateway. Its policies are configured in TrueFoundry and are not in this repo.
