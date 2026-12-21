# IntelliWork — AI-Judged Work Marketplace

A prototype work marketplace where task completion is judged by GenLayer Intelligent Contracts (LLM consensus) instead of a platform arbitrator: post a task, an agent claims and delivers, and the evaluation/dispute verdicts are read back onchain.

**Status: testnet prototype.** The frontend in this repo targets **GenLayer Studionet** (chain ID `61999`, native currency `GEN`, RPC `https://studio.genlayer.com/api`). It is not a production marketplace, has no real-money escrow claim, and no live deployment URL is recorded in this repository — run it locally (below) or see the author's [portfolio](https://devajibola.me).

## How it works

1. **Post** — a requester connects an injected wallet (MetaMask target in wagmi config) and calls `post_task(title, description, requirements, reward_gen, deadline_blocks)` on the work contract. The current UI hardcodes `deadline_blocks = 1000` and sends `value: 0`.
2. **Claim & deliver** — an agent calls `claim_task(task_id)`, then `submit_work(task_id, deliverable_url, evidence)`. Task statuses in the UI: `OPEN → CLAIMED → SUBMITTED → COMPLETE`, plus `DISPUTED`.
3. **Evaluate** — `evaluate_submission(task_id, title, requirements, deliverable_url, evidence)` is called on the evaluation contract; the verdict is read via `get_evaluation(task_id)` as `{ verdict: APPROVE | PARTIAL | REJECT, score, payout_percentage, reasoning }`.
4. **Approve or dispute** — the requester can call `approve_work(task_id)` or `open_dispute(task_id, reason)` on the work contract. Dispute outcomes are read from the dispute contract (`get_dispute_count`, `get_dispute`) as `{ verdict: AGENT_WINS | REQUESTER_WINS | SPLIT, agent_payout_pct, requester_payout_pct, reasoning }`.
5. **Verdict log** — `/verdict/[id]` renders the stored evaluation and dispute records for a task.

Routes: `/` (overview), `/tasks` (marketplace), `/tasks/post`, `/tasks/[id]` (claim/submit/evaluate/approve/dispute), `/verdict/[id]`, `/dashboard/requester`, `/dashboard/agent` (reads `get_agent_completed_count`).

## Architecture

| Layer | What is in this repo |
| --- | --- |
| Frontend | Next.js 16.2.2 (App Router), React 19.2.4, TypeScript 5, Tailwind CSS 4 |
| Wallet / chain | wagmi 3 + viem 2, injected connector, custom Studionet chain definition (`app/lib/wagmi.ts`) |
| Contract client | `genlayer-js` 0.28 (`createClient`, `readContract`, `writeContract`, `waitForTransactionReceipt`) in `app/lib/genlayer.ts` |
| Data fetching | TanStack React Query provider; task reads via `get_task_count` / `get_task` (`app/lib/hooks/use-tasks.ts`) |
| Contracts | Three Intelligent Contracts referenced by address only: **work**, **evaluation**, **dispute** (see below) |

### Contracts (addresses are configuration, not code)

Contract addresses are **not hardcoded in this repository** and the Intelligent Contract source is **not included** here. They are supplied at build/run time via environment variables, so this README intentionally lists no addresses:

| Env var | Role in the frontend |
| --- | --- |
| `NEXT_PUBLIC_WORK_CONTRACT` | `post_task`, `claim_task`, `submit_work`, `approve_work`, `open_dispute`, `get_task`, `get_task_count`, `get_agent_completed_count` |
| `NEXT_PUBLIC_EVALUATION_CONTRACT` | `evaluate_submission`, `get_evaluation`, `has_evaluation` |
| `NEXT_PUBLIC_DISPUTE_CONTRACT` | `get_dispute`, `get_dispute_count` |
| `NEXT_PUBLIC_RPC_URL` | Optional RPC override; defaults to `https://studio.genlayer.com/api` |

Because the contract source is absent, payout/escrow mechanics inside the contracts cannot be verified from this repo alone. Note the frontend sends `value: 0` on writes, so do not read the `reward_gen` field as proof of funded escrow.

## Local setup

The runnable Next.js app lives in the `app/` subdirectory (that is where `package.json` and `package-lock.json` are):

```bash
git clone https://github.com/ajibola-dev/intelliwork
cd intelliwork/app
npm install
```

Create `app/.env.local` with the three contract addresses for your Studionet deployment (there is no `.env.example` in the repo yet):

```bash
NEXT_PUBLIC_WORK_CONTRACT=0x...
NEXT_PUBLIC_EVALUATION_CONTRACT=0x...
NEXT_PUBLIC_DISPUTE_CONTRACT=0x...
# optional
NEXT_PUBLIC_RPC_URL=https://studio.genlayer.com/api
```

Then:

```bash
npm run dev     # http://localhost:3000
npm run build   # production build
npm run start   # serve the production build
npm run lint    # eslint
```

You will need a browser wallet that can connect to GenLayer Studionet (chain ID `61999`) to post/claim/submit; read-only pages fetch tasks and verdicts from the RPC endpoint. Without valid contract addresses in `.env.local`, onchain reads will fail.

## Project structure

```text
.
├── README.md                  # this file
├── app/                       # the runnable Next.js app (run npm commands here)
│   ├── app/                   # routes: /, /tasks, /tasks/post, /tasks/[id],
│   │                          #         /verdict/[id], /dashboard/{requester,agent}
│   ├── components/            # navbar + task card, status badge, address tag, button
│   ├── lib/
│   │   ├── genlayer.ts        # contract addresses from env, read/write clients
│   │   ├── wagmi.ts           # Studionet chain + injected-wallet config
│   │   ├── providers.tsx      # Wagmi + React Query providers
│   │   └── hooks/use-tasks.ts # get_task_count / get_task reads
│   ├── package.json           # scripts: dev, build, start, lint
│   └── vercel.json            # CSP headers for deployment
└── components/, lib/, public/ # stale duplicate copies at repo root (see Limitations)
```

## Verification / proof

- Source: <https://github.com/ajibola-dev/intelliwork>
- Author portfolio: <https://devajibola.me>
- Network referenced in code: GenLayer Studio / Studionet — <https://studio.genlayer.com> (chain ID `61999` in `app/lib/wagmi.ts`)
- Contract surface a reviewer can check in minutes: `grep -R "functionName:" app/app app/lib` lists every contract call the UI makes; `app/lib/genlayer.ts` shows exactly how addresses and clients are wired.

There are no automated tests in this repo, and no deployment URL or contract addresses are recorded in it, so onchain behaviour should be verified by running the app against a known Studionet deployment.

## Limitations & roadmap

Known limitations, stated plainly:

- **Prototype on a test network.** Studionet only; no mainnet, production users, or transaction-volume claims.
- **Contract source and addresses are not in this repo** — only the frontend client calls are. Adding the Intelligent Contract source, deployment records, and an `.env.example` is the top roadmap item.
- **Duplicate stale tree at the repo root.** `app/`, `components/`, and `lib/` also exist at the root without a root `package.json`; recent commits touch the nested `app/` copy. Treat `app/` as canonical and the root copies as cleanup debt to remove.
- **No escrow proof from the frontend:** writes send `value: 0`; `deadline_blocks` is hardcoded to `1000`; the reward is rounded to a whole GEN amount in the post-task form.
- **Dispute resolution is read-only in the UI:** the app can open a dispute and display a dispute verdict, but exposes no call that triggers dispute adjudication.
- **No tests, no license file** in the repository yet.

Roadmap: publish contract source + addresses with explorer links, add `.env.example`, remove the duplicated root tree, add tests for the task lifecycle, and only then consider a public deployment link.

## Author

**Ajibola Malik Olaleke** — mathematical reasoning, AI evaluation, and Web3 development.
Portfolio: <https://devajibola.me> · GitHub: <https://github.com/ajibola-dev>
