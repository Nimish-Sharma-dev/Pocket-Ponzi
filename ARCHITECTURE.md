# Pocket Ponzi — Architecture

## Overview

Pocket Ponzi is envisioned as a simulated marketplace consisting of participants, assets, transactions, and an evolving virtual economy.

The architecture should support both human-controlled participants and autonomous AI agents.

## Core Components

### 1. Marketplace
Responsible for:
- Listing available assets.
- Managing asset ownership.
- Handling buying and selling.
- Maintaining marketplace state.

### 2. Economy Engine
Responsible for:
- Virtual currency.
- Wallet balances.
- Asset valuation.
- Supply and demand.
- Market activity.

### 3. Trading Engine
Responsible for:
- Processing transactions.
- Validating trades.
- Updating ownership.
- Maintaining transaction records.

### 4. Agent System
Responsible for:
- Creating autonomous participants.
- Defining agent personalities.
- Executing trading strategies.
- Reacting to market conditions.
- Managing agent portfolios.

### 5. Human Participants
Responsible for:
- User accounts.
- Personal wallets.
- Asset creation.
- Trading interactions.
- Marketplace exploration.

### 6. Market Simulation
Responsible for:
- Market events.
- Price movements.
- Economic activity.
- Simulation cycles.
- Emergent market behaviour.

## Initial Data Entities

| Entity | Description |
|---|---|
| User | Human marketplace participant |
| Agent | Autonomous marketplace participant |
| Asset | Tradable marketplace item |
| Wallet | Virtual currency balance |
| Transaction | Completed trade |
| Listing | Asset offered for sale |
| MarketEvent | Event influencing the economy |

## Architectural Principles

- Keep the economy independent of the user interface.
- Separate agent decision-making from transaction execution.
- Validate every transaction through the trading engine.
- Maintain transaction history.
- Make simulation behaviour reproducible where possible.
- Keep components modular and extensible.

## Technology Stack

**Status: Undecided**

Technology choices will be documented once the initial implementation direction is established.

