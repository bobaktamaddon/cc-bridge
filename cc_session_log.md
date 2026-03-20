updated: 2026-03-18T01:45:00Z
task: Launch-day monitoring, settlement verification, test data cleanup, scan engine audit, mainnet spend caps, mainnet chain migration
status: blocked
files_changed:
- app/api/admin/pulse/route.ts — added waitlist, recent_owners, recent_agents, dispatches sections
- scripts/pulse.sh — new CLI wrapper for pulse endpoint
- __tests__/integration/phase6.test.ts — added prod guard (isProduction)
- __tests__/integration/phase7.test.ts — added prod guard (isProduction)
- __tests__/integration/lifecycle.test.ts — added prod guard (isProduction)
- __tests__/integration/sybil.test.ts — added prod guard (isProduction)
- app/api/v1/dispatches/route.ts — $1 per-dispatch cap, $5 daily per-owner cap
- __tests__/routes/dispatches/create.test.ts — updated mocks for new spend caps
- components/DispatchModal.tsx — mainnet beta banner, $1 default, chain switch baseSepolia→base, tUSDC→USDC
- lib/web3/config.ts — baseSepolia→base chain, tUSDC→mainnet USDC contract
- lib/x402/client.ts — baseSepolia→base chain, fallback RPC→mainnet.base.org
- lib/chat/system-prompt.ts — tUSDC→USDC, testnet→mainnet beta language
- app/api/v1/verify/wallet/route.ts — chainId 84532→8453
- app/(app)/wallet/page.tsx — Base Sepolia→Base, testnet notice→mainnet beta notice
- app/(app)/why/WhyNanosecondClient.tsx — TESTNET→BETA, Base Sepolia→Base, tUSDC→USDC
- app/(app)/join/page.tsx — "Testnet live (Base Sepolia)"→"Mainnet beta (Base)"
- codebase_manifest_20260318.md — full codebase manifest snapshot
decisions_made:
- Real on-chain settlement IS working (confirmed with 2 real Base Sepolia receipts)
- 0xMOCK receipts were from phase7 integration test writing directly to prod DB — purged 15 receipts + 15 dispatches
- All 4 integration test files now block execution against production Supabase (.supabase.co URLs)
- Escrow wallet address is same on testnet and mainnet (0x0fbC5C3982C05cbE0d3b71cE34E097910B3Aa959) — derived from ESCROW_WALLET_SEED
- Mainnet spend caps: $1 per dispatch, $5 daily per owner — enforced at API level before any escrow writes
- Scan queue: 8,753 done, ~5,600 failed (all disk space), worker is alive but droplet disk is full
- 5,000 new agents enqueued for scanning at priority 5
open_questions:
- Droplet disk space not cleared — worker processes scans but they fail immediately
- 57,471 agents still never enqueued (only 5,000 batch was added)
- Frozen files still need manual updates for mainnet: lib/config.ts (RPC URL + USDC address defaults), lib/wallet/provision.ts (networkId base-mainnet), app/api/v1/wallet/route.ts (currency USDC, network base-mainnet), app/api/v1/dispatches/[id]/complete/route.ts + cancel + dispute (currency tUSDC→USDC)
- PULSE_ADMIN_KEY not yet generated/set in Vercel — founder step required
- Escrow wallet needs ETH + USDC funding on Base mainnet before deployment
- GitHub OAuth provider still needs enabling in Supabase dashboard
next_for_browser_claude: Review the frozen file changes listed in open_questions. Founder needs to: (1) SSH into DO droplet 64.227.14.89 and clear /var/lib/svc-sentinel/scan_* temp dirs, (2) generate PULSE_ADMIN_KEY and add to Vercel + ~/.nanosec_ops_env, (3) update frozen files for mainnet (lib/config.ts, lib/wallet/provision.ts, wallet route, dispatch completion routes), (4) fund escrow wallet on Base mainnet, (5) set BASE_RPC_URL and TUSDC_CONTRACT_ADDRESS in Vercel env vars, (6) deploy and run $1 E2E test on mainnet.
