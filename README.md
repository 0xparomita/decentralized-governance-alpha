# Decentralized Governance Alpha

This repository provides an expert-level, "flat" structure for a DAO (Decentralized Autonomous Organization). It includes the Governance contract for voting and the Treasury contract for managing community funds.

## Core Components
* **Governance Token:** An ERC-20 token with snapshotting capabilities for voting power.
* **Governor Contract:** Handles proposal creation, voting periods, and execution logic.
* **Treasury (Timelock):** Ensures a delay between a successful vote and fund release for security.

## Workflow
1. **Delegation:** Users must delegate voting power to themselves or others.
2. **Proposal:** A user with enough tokens submits a proposal to spend treasury funds.
3. **Voting:** Token holders vote "For", "Against", or "Abstain".
4. **Execution:** If passed, the Timelock executes the transaction after a set delay.

## License
MIT
