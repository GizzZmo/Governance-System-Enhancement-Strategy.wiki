# Sui Governance Module Wiki
Welcome to the official wiki for the Sui Governance Module! This project provides a comprehensive, modular, and secure framework for decentralized governance on the Sui blockchain.

### 1. Introduction & Overview
The Sui Governance Module is a suite of smart contracts designed to empower communities to make collective decisions regarding protocol upgrades, treasury management, parameter changes, and other critical aspects of a decentralized system. It features:

Modular Design: Core functionalities like proposal management, staking, treasury, and execution logic are separated into distinct modules for clarity, security, and upgradability.

Hybrid Voting: A flexible voting mechanism incorporating quadratic voting, reputation scores, and time-weighted bonuses to promote fair and engaged participation.

Secure Treasury: An on-chain treasury with multi-signature capabilities for direct withdrawals and governance-controlled funding for approved proposals.

Capability-Based Access Control: Robust security patterns using capabilities to manage administrative actions and interactions between modules.

Configurable Parameters: Key system parameters can be updated via governance proposals.

This wiki serves as a central hub for all information related to the Sui Governance Module.

### 2. Core Concepts
Proposals: Formal suggestions submitted by community members for a vote. Types include:

General Proposals

Parameter Change Proposals (Minor & Critical/Vetoable)

Funding Proposals

Emergency Proposals

Voting Mechanism:

Quadratic Voting: Reduces the power of large token holders by weighting votes by the square root of stake.

Reputation Score: Users and validators earn reputation for positive participation, which adds weight to their votes.

Time-Weighted Bonus: Early voters receive a small bonus, encouraging timely participation.

Delegation: Users can delegate their voting power to trusted representatives (managed in delegation_staking.move).

Quorum: The minimum percentage of total staked tokens that must participate in voting for a proposal to be considered valid. This is adaptive based on proposal type.

Treasury: An on-chain fund managed by the community. It can be funded through various means and disburses funds based on approved funding proposals or multi-sig approvals.

Capabilities: Special objects that grant specific permissions to call restricted functions, enhancing security and access control between modules.

### 3. Architecture
The Sui Governance Module is built with a modular architecture to ensure separation of concerns, upgradability, and enhanced security.

3.1. Smart Contract Modules
The system comprises the following core smart contract modules located in the sources/ directory:

governance.move:

Purpose: Manages the lifecycle of proposals: submission, voting logic (quadratic, reputation, time-weighting), and final validation checks (quorum, vote thresholds).

Key Interactions: Reads stake/reputation from delegation_staking.move; calls proposal_handler.move for execution.

(Full source code available in artifact sui_governance_core_code_final_v1)

delegation_staking.move:

Purpose: Handles validator registration, user staking of SUI tokens, delegation of stake, management of user/validator reputation scores, and tracks the total SUI staked in the system (GovernanceSystemState).

Key Interactions: Provides stake and reputation data to governance.move; allows users to manage their stake; admin functions for parameter updates (e.g., min_validator_stake_threshold) callable by proposal_handler.move via StakingAdminCap.

(Full source code available in artifact sui_delegation_staking_code_final_v1)

treasury.move:

Purpose: Manages the community treasury (TreasuryChest). Handles deposits, governance-approved funding disbursements, and direct multi-signature withdrawals.

Key Interactions: Receives calls from proposal_handler.move (via TreasuryAccessCap) for funding; admin functions for configuration (e.g., min_approvals_required) callable by proposal_handler.move via TreasuryAdminCap.

(Full source code available in artifact sui_treasury_code_final_v1)

proposal_handler.move:

Purpose: Acts as the execution engine. Contains specific logic to enact approved proposals based on their type.

Key Interactions: Called by governance.move (authorized by ProposalExecutionCap); interacts with treasury.move and delegation_staking.move to perform actions like fund transfers or parameter updates, using their respective Admin Capabilities.

(Full source code available in artifact sui_proposal_handler_code_final_v1)

3.2. Visual Diagrams
Visual representations of the architecture help in understanding the system's structure and data flow.

Component Diagram: Shows the main smart contract modules, shared objects, owned objects, capabilities, and their primary relationships.

(Refer to artifact sui_governance_visual_aids_desc for a detailed description of this diagram. The Mermaid code to generate it is in artifact mermaid_component_diagram_governance_v1.)

Sequence Diagram (Funding Proposal Execution): Illustrates the sequence of calls and interactions when a funding proposal is successfully voted on and executed.

(Refer to artifact sui_governance_visual_aids_desc for a detailed description of this diagram. The Mermaid code to generate it is in artifact mermaid_sequence_diagram_governance_v1.)

3.3. Key Shared & Owned Objects
GovernanceSystemState (Shared): Managed by delegation_staking.move; stores global staking parameters like total staked SUI and minimum validator stake.

TreasuryChest (Shared): Managed by treasury.move; holds the community funds and treasury configuration.

Proposal (Shared): Created by governance.move for each proposal; instances are shared for voting.

StakedSui (Owned): Created and managed by delegation_staking.move; owned by individual stakers, representing their staked SUI and reputation.

Validator (Shared): Created and managed by delegation_staking.move; represents registered validators.

Capability Objects (AdminCap, TreasuryAccessCap, TreasuryAdminCap, ProposalExecutionCap): Special owned objects that grant permissions for specific administrative or restricted actions.

### 4. Getting Started & Deployment
4.1. Prerequisites
Sui CLI: Ensure you have the latest Sui command-line interface installed.

Move Language: Familiarity with the Move programming language.

jq: For parsing JSON output from the deployment script.

4.2. Setup
Clone the Repository:

git clone <your-repository-url>/hybrid-governance.git
cd hybrid-governance

Review Move.toml:

This file defines the package and its dependencies.

(Refer to artifact sui_gov_movetoml_v1 for the file content.)

4.3. Deployment
The scripts/deploy.sh script automates the building and publishing of the package to the Sui network.

Script Overview:

Builds the Sui Move package.

Publishes the package using sui client publish.

Extracts key information from the JSON output:

Package ID.

Shared Object IDs (TreasuryChest, GovernanceSystemState).

Capability Object IDs (owned by the deployer initially).

Deployment Steps:

Ensure your Sui client is configured for the desired network (devnet, testnet, mainnet).

Make the script executable: chmod +x scripts/deploy.sh.

Run the script: ./scripts/deploy.sh.

Post-First Publish:

Update hybrid_governance_pkg = "<NEW_PACKAGE_ID>" in Move.toml with the Package ID output by the script.

Re-run sui move build --path ..

Re-run ./scripts/deploy.sh to publish the upgrade.

Crucially, transfer the capability objects (e.g., StakingAdminCap, TreasuryAdminCap, ProposalExecutionCap, TreasuryAccessCap) from the deployer's address to the intended administrative entity or the governance module itself (this might involve a dedicated capability manager contract or transferring to an address that will be used by an automated keeper to call execute_proposal).

(Refer to artifact sui_gov_deploy_script_v1 for the full deployment script and detailed next steps.)

### 5. How to Use the Governance Module (User Interactions - Conceptual)
This section outlines typical user interactions. Actual CLI commands or UI interactions would depend on client-side tooling.

Staking SUI:

Call delegation_staking::stake_sui(system_state, coins_to_stake, ctx).

Delegating Stake:

Call delegation_staking::delegate_sui(staked_sui_obj, validator_obj, ctx).

Submitting a Proposal:

Prepare proposal details (description, type, specific data like funding amount/recipient or parameter change info).

Call governance::submit_proposal(...) providing all necessary arguments, including references to GovernanceSystemState and Clock.

Voting on a Proposal:

Identify the shared Proposal object ID.

Provide your StakedSui object.

Specify your vote (support, against, veto).

Call governance::hybrid_vote(proposal_obj, staked_sui_obj, support_bool, veto_bool, clock_obj, ctx).

Executing a Proposal:

After the voting period ends, anyone can call governance::execute_proposal(...), providing the Proposal object, relevant system state objects, and all required Capability objects.

Treasury Interactions:

treasury::deposit_funds(...) to add funds.

Approvers can use propose_direct_withdrawal, approve_direct_withdrawal, and execute_direct_withdrawal for multi-sig operations.

### 6. Developer Guide & Contributing
We welcome contributions from the community!

Contribution Guidelines: Please refer to the CONTRIBUTING.md file for detailed information on how to contribute, coding standards, the PR process, and finding issues.

(An outline for CONTRIBUTING.md is available in artifact sui_governance_contributing_outline.)

Testing: The /tests directory will contain unit and integration tests for each module. Ensure any contributions include relevant tests.

### 7. Real-World Use Cases
This governance module is designed to be versatile. Potential applications include:

DAO Treasury Management (e.g., Grant DAOs)

Protocol Parameter Updates for DeFi or other dApps

NFT Community Project Governance

Ecosystem Fund Allocation

Gaming Guild Asset Management and Strategy Decisions

(Refer to the docs/use_cases.md outline in artifact sui_governance_use_cases_outline for more detailed scenarios.)

### 8. Advanced Topics & Future Considerations
Security:

The system relies on Sui's security model and Move's safety features.

Capability-based access control is used extensively.

The treasury includes multi-sig functionality.

Critical: Comprehensive smart contract audits are essential before mainnet deployment.

Proof of Solvency Context: The on-chain nature of the TreasuryChest provides inherent transparency of its SUI balance.

Cross-Chain Governance: Future enhancements could explore secure protocols for enabling this governance module to interact with or influence decisions on other blockchains.

(Refer to artifact sui_governance_strategy_security_expansion_v1 for more details on these strategic considerations.)

This wiki provides a starting point. We encourage the community to help expand and refine this documentation.