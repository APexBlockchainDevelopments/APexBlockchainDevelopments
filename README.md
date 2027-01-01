# Austin Patkos

Founder of [Apex Technologies](https://apextechnologies.dev). I build software, smart contracts and AWS systems, and I test them the way a real attacker would.

### Main work: Apex Technologies

- **Build:** web apps, SaaS products, smart contracts and AWS backends for clients, plus our own product, [CheerScreen](https://cheerscreen.com), a live photo wall for venue TVs that I designed, built and run on AWS
- **Break:** penetration tests and smart contract reviews through [Apex Offensive](https://apexoffensive.net), our security practice. In 2026 that included web app and API tests for three clients.

I'm also co-founder and lead engineer at [mWire](https://mwire.co), covering its apps, smart contracts and AWS backend. Reach me on [LinkedIn](https://www.linkedin.com/in/austin-patkos-5578b8184/).

### Selected work

**Smart contracts and DeFi**
- **[Resolv V2 contracts](https://github.com/resolv-finance/V2-prototype-contracts):** a prototype for reversing stolen token transfers, with disputes decided by an on-chain vote. I was co-founder and CTO, and I wrote every commit. Omniscia audited it, and the [findings and fixes](https://github.com/resolv-finance/V2-prototype-contracts/issues?q=is%3Aissue) are public.
- **[StableSwap hook for Uniswap v4](https://github.com/APexBlockchainDevelopments/uniswap-v4-stableswap-hook) (Solidity):** a stablecoin pool with a planted rounding mistake, the kind that drained Balancer v2. One attack takes 99% of the pool in a single transaction. A second one got past the first fix and both fuzzers, and is closed too.
- **[Loan marketplace audit](https://github.com/APexBlockchainDevelopments/Decentralized-Loan-Market-Place/blob/main/audit/REPORT.md):** a security review of my own lending contract. It has 11 findings, two of them critical, with working attacks, a fuzz test and Halmos proofs for the fixed version.
- **[Solana loan marketplace](https://github.com/APexBlockchainDevelopments/solana-loan-marketplace) (Rust):** a port of that contract to Solana that can be drained in six ways, 14 working attacks, the fixed version, and a review of both.
- **[K2 lending protocol](https://code4rena.com/reports/2026-04-k2#h-12-zero-balance-collateral-opt-in-can-make-unhealthy-positions-unliquidatable) (Rust, Stellar):** credited with a High severity finding, H-12, in Code4rena's public report.
- **[Calculator in Huff](https://github.com/APexBlockchainDevelopments/HuffSimpleCalculator):** checked math in EVM assembly. Halmos proves that five of the six functions match Solidity, and a Rust fuzzer covers all six.

**Applications and AI**
- **[Patch verifier](https://github.com/APexBlockchainDevelopments/patch-verifier) (TypeScript, Docker):** checks that a security fix holds by attacking the old and the new version of an app. Run on the five fixes Vite needed for one hole in 2025, it fails the first four and passes the fifth.
- **[SecurePay](https://github.com/APexBlockchainDevelopments/secdev-demo):** an AI-built payments API, seven working attacks on it, the fix, and what the fix missed. Code for my BSidesCache 2026 talk.
- **[Agent attack lab](https://github.com/APexBlockchainDevelopments/agent-attack-lab) (Python):** seven prompt injection attacks on an AI support agent, the seven rules that stop them, and a search for anything they miss.
- **[secdev-lab](https://github.com/APexBlockchainDevelopments/secdev-lab):** forged Stripe webhooks, a lending oracle in the wrong unit, and an AI code reviewer that listens to the author. Includes attacks, fixes, tests and custom Semgrep rules.
- **[0xStudy](https://github.com/APexBlockchainDevelopments/0xStudy):** 280 spot-the-bug questions from public bug reports, audit contests and real exploits, with a validator that refuses unfair questions and a checker for the sources.

**AWS and infrastructure**
- **[AWS tamper alarm](https://github.com/APexBlockchainDevelopments/aws-tamper-alarm) (TypeScript, Terraform):** mails you when a Lambda function runs something you didn't ship. Tested by attacking it in a simulated AWS account.
- **[DynamoDB index backfill](https://github.com/APexBlockchainDevelopments/dynamodb-index-backfill):** a Rust Lambda function that adds index fields to the records already in a table. It starts as a dry run, can resume, and names the records it couldn't fill.
- **Resolv backend in Rust:** sign-up, email verification, price feeds and transaction lookups, built for AWS Lambda and DynamoDB. I wrote all of the Rust. The code is private.

**Games and client work**
- **[ThetaPlay](https://devpost.com/software/thetaplay):** a game hub on the Theta Network for desktop and mobile, with Unity games, token rewards and an AWS backend. I built it alone, and it earned an Honorable Mention in Theta's 2023 hackathon.
- **Cyko KO:** two years of client work on Theta. I built a comic site for NFT holders, four Unity games and a token store.

### Track record

- **Paid findings:** one Critical and one High on [HackenProof](https://hackenproof.com/hackers/Apex)
- **Bounty triage:** more than 300 reports judged for a security firm, across four smart contract programs
- **Speaking:** *Balancing Speed and Security in the Age of AI-Generated Code*, [BSidesCache 2026](https://www.bsidescache.org/schedule-1)
- **Teaching:** more than 50,000 students on Udemy

### Skills

**Smart contracts and DeFi**
- Solidity audits backed by working exploits: access control, reentrancy, signatures, upgradeable proxies, oracles and rounding
- DEXs, Uniswap v4 hooks, order books, perpetuals, lending, vaults, staking and stablecoins
- Formal verification with Halmos, fuzzing and invariant tests with Foundry and Medusa, and custom fuzzers in Rust
- Bridges, layer 2s, validators and consensus
- Beyond the EVM: Rust on Solana, Stellar and the Internet Computer, Move on Sui

**Applications and AI**
- Web, API and mobile testing: broken access control, sessions and JWTs, injection, race conditions and business logic
- LLM apps: prompt injection, jailbreaks, RAG and tool abuse
- Source code review, including AI-written code
- OSINT, attack surface mapping and threat modeling

**AWS and infrastructure**
- Infrastructure as code in Terraform, CDK and CloudFormation
- Lambda in Rust and Node.js, API Gateway, DynamoDB, S3, CloudFront, Cognito, EventBridge and SES
- Least-privilege IAM, logging, alerting, log analysis and outage planning
- Dependency and supply chain monitoring

**Languages and tools**
- Solidity, Rust, TypeScript, JavaScript, Python and C#, with React, Next.js and Unity
- Foundry, Halmos, Medusa, Slither, Aderyn, Semgrep, Burp Suite and Docker

### Certifications

CompTIA PenTest+ (2026), TCM Practical AI Pentest Associate (2026), CompTIA Security+ (2023), INE eJPT (2021)
