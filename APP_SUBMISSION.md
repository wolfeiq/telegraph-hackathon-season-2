# Apps & Agents submission packet

## Entry

- **Working title:** Telegraph Invoice Guard
- **Track:** Apps & Agents
- **Primary mission:** Consumer Automation
- **Intent purchased:** `URL_SAFE_GENERAL`
- **Repository:** https://github.com/wolfeiq/telegraph-hackathon-season-2
- **Network:** Telegraph testnet / Base Sepolia (`84532`)
- **Working link:** https://github.com/wolfeiq/telegraph-hackathon-season-2/actions/runs/46715124833
- **Qualifying workflow revision:** `e837328fca2d9ef262463703f9517ecb03b7961f`
- **Committed evidence revision:** `a41e5c73560fa7d4c80921c9a2d32b144246f4e8`
- **Demo link:** add the final 2-5 minute recording URL
- **Bounties star username:** `wolfeiq` (confirm the star before filing)

## Short public summary

Telegraph Invoice Guard is a buyer-side agent that reviews a supplier payment
URL before an automated invoice workflow releases funds. It purchases ranked
`URL_SAFE_GENERAL` intelligence through Telegraph, verifies the returned answer
and per-call receipt, combines the website finding with supplier identity,
processor approval, sanctions and adverse-media findings, and returns `HOLD`,
`REVIEW` or `RELEASE`. Unknown, malformed and unavailable answers fail closed
to review. The repository includes an offline Provider implementation, replay
and evaluation tooling, and a paid testnet consumer at
`apps/invoice-agent/telegraph_invoice_agent.mjs`.

## Five commercial questions

### Who is it for?

Invoice automation platforms, procurement teams and autonomous payment agents
that need to decide whether an unfamiliar supplier payment page is safe enough
to continue reviewing. The check runs once per new or changed payment URL.

### What does it improve?

The agent turns a raw URL-reputation answer into a documented invoice action.
It preserves uncertainty, verifies the URL binding and keeps other buyer-side
checks in the decision instead of allowing a favorable website result to
authorize payment by itself.

### What does it do today?

The repository contains a reproducible local Provider, buyer decision logic,
failure handling, offline replay, synthetic evaluation and measured local load
evidence. On 1 December 2026, workflow run `46715124833` made one autonomous
$0.01 x402 purchase on Base Sepolia. Telegraph routed `URL_SAFE_GENERAL` to
PREFLIGHT Infrastructure Signals, returned `Safe` with signal hash
`0x8735815d472736aa28ba074555ada9576e01b252b4749c212d4c861a77902810`,
and supplied receipt
`0x7903785aaa52c4bffc8c0fecf04f3b91b4d7bd82cb3743d26c8367707bdf4acc`.
The provider duration was 922 ms and the buyer action was `RELEASE`.

### Why would someone adopt it?

The buyer gets a single `HOLD`, `REVIEW` or `RELEASE` outcome while retaining
the evidence that produced it. The agent fails closed on unknown or malformed
answers, limits each testnet payment explicitly and does not visit the submitted
payment URL to classify it.

### How can someone try it?

Follow `apps/invoice-agent/README.md` for the live testnet purchase or the root
README for the fully offline demo. The repository owner maintains the reference
implementation.

## Reproduction

### Offline path

Follow the root README to create the Python 3.11 environment, publish the demo
snapshot, start Uvicorn and run the local buyer integration. This path is
synthetic and does not count as a Telegraph purchase.

### Qualifying paid path

1. Install Node.js 20 or later.
2. Run `npm install` in `apps/invoice-agent`.
3. Create a fresh private case outside Git.
4. Use a Base Sepolia wallet funded with test USDC and set an explicit per-call cap.
5. Run `telegraph_invoice_agent.mjs` once.
6. Preserve the sanitized result and receipt in restricted storage.
7. Give reviewers the repository, exact revision and a public-safe evidence row.

## Evidence table

| Evidence | Current state | Submission reference |
| --- | --- | --- |
| Working local Provider and buyer rules | Complete, synthetic/local | Root README and `RELEASE.md` |
| Failure handling | Complete locally | `422`, `409`, `503`, malformed and unreachable paths in repository docs |
| Load and recovery evidence | Complete locally | 600-second result and recovery hashes in `RELEASE.md` |
| Autonomous Telegraph purchase | Complete, live testnet | Run `46715124833`; receipt `0x7903785aaa52c4bffc8c0fecf04f3b91b4d7bd82cb3743d26c8367707bdf4acc`; tx `0x88ed72abb1d4c09ab8e65f77b408905312f25a95a873b9ce219a62a42c3610c3` |
| Actual serving miner and signal | Complete, live testnet | Provider ID `20260828`; receipt miner `6255`; signal `0x8735815d472736aa28ba074555ada9576e01b252b4749c212d4c861a77902810` |
| Buyer action from paid response | Complete, live testnet | `Safe` + four passing buyer checks produced `RELEASE` |
| Reasonable live failure case | Complete | Diagnostic run `46711929735` rejected a mismatched payment network before signing or charging and produced no release action |
| Independent developer test | Pending | Add tester and approved public-safe reference |
| Demo video | Pending | Add URL |

The committed sanitized record is
`evidence/telegraph-paid-evidence-46715124833.json`. The original GitHub Actions
artifact is retained for 30 days with digest
`sha256:c82c6ec106f61f2d229f919d6c4b7c1137fe3fde263b128056fa600ea65af55e`.

## Demo script (2-5 minutes)

1. **Problem (20 seconds):** an automated invoice workflow receives a supplier
   payment URL but needs evidence before continuing.
2. **Inputs (20 seconds):** show the private case structure with the URL hidden
   and the other finding statuses visible.
3. **Purchase (45 seconds):** run one capped testnet request and explain that
   Telegraph routes `URL_SAFE_GENERAL` to a ranked Provider.
4. **Evidence (45 seconds):** show the serving miner, result shape, field
   status, signal hash, cost and per-call receipt hash.
5. **Decision (30 seconds):** show how the website finding and other checks
   produce `HOLD`, `REVIEW` or `RELEASE`.
6. **Failure (30 seconds):** show that an unavailable or invalid response does
   not release payment.
7. **Reproduce (20 seconds):** show the two READMEs and state the testnet cost,
   requirements and limitations.

## Known limitations

- The paid flow is testnet economics, not production customer demand.
- The Provider baseline uses abuse-feed evidence and returns `Unknown` on an
  unconfirmed miss; it cannot claim a site is safe from absence alone.
- The committed evaluation material is synthetic; there is no 450-case blind
  quality result.
- CERT-only operation has incomplete coverage; recurring source permissions
  and PhishTank access are separate operational work.
- Local load results do not prove public deployment latency.
- A website verdict is one buyer finding and never overrides a failed supplier,
  processor, sanctions or adverse-media check.

## Final form checklist

- [ ] Team/contact information
- [x] Apps & Agents track and Consumer Automation mission confirmed
- [x] Working/reviewer link and qualifying revision
- [ ] GitHub username that starred the Telegraph bounties repository
- [x] Successful paid purchase receipt and actual serving miner
- [x] Testnet network, cost and spending limit disclosed
- [ ] 2-5 minute demo URL
- [x] Beginner-friendly run instructions
- [x] Reasonable failure case
- [x] Short public summary
- [ ] Public update/tutorial links and independent testing evidence
- [ ] Showcase and buyer-introduction permissions selected
- [ ] Submitted through the official H2 website before 1 December 2026,
      23:59 UTC


