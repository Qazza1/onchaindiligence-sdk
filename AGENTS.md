# Agent instructions — OnChainDiligence TypeScript SDK

This is a public repository. Start with README.md, package.json, docs/SDK_0.10.0_RELEASE_CHECKLIST.md and the relevant commerce or provider client source/tests. Do not publish confidential project or operational data. Maintainers may supply additional approved task context separately.

## Working rules

- Read the assigned task, current repository files and actual branch/head before changing anything. Preserve unrelated work. Use an isolated branch/worktree, focused changes, existing dependency lockfiles and test scripts; never run a live paid canary, submit a transaction, deploy, change production settings, or perform migrations without explicit authorization.
- Preserve payment intent, external authorization, provider assertions, independently observed settlement and receipt integrity as distinct concepts. Never infer authorization, delivery, safety or compliance from a signature or transfer alone. Preserve uncertainty, exact network/asset/atomic amounts, stable operation identity and safe recovery. Never create new payment identity on an ambiguous outcome.
- Keep secrets and customer/tenant data out of source, logs, fixtures, screenshots and PRs. Use synthetic fixtures. Treat stale/unavailable providers as unknown/error rather than successful empty results.
- Report exact changed behavior, branch/commit, PR, scoped tests and limitations. Merged code is not proof of live deployment or feature enablement. Record material status in the task-linked PR/issue; maintainers coordinate project-level status separately. Do not publish private operational context.

## SDK-specific
- External executor owns authorization, signing, submission and funds; preserve caller-owned policy, operation/recovery identity and payment rail separation. Keep Free onboarding explicit; never silently turn a quota refusal into a paid request. Do not leak recovery credentials/finalization capabilities into receipts or examples.
- Preserve public contracts, compatibility and exact unit conversion. Maintain exported API/types, strict quote/asset/network checks, no retry/redispatch after uncertainty, and correct source semantics. Do not weaken validation or relax package peer constraints merely to pass installation.
- Check package.json scripts at current head: npm run build and npm test (build + node --test test/*.test.mjs), targeted tests and packed-consumer validation when public exports or install behavior change. Do not publish or bump release version unless explicitly scoped. Use synthetic/mocked external transport; no funded signer or live commerce canary.
