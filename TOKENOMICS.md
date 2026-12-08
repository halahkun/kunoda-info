# KUNO Tokenomics

Version 1.0

Status: Community Pilot

---

# Overview

KUNO utilizes a reward-based emission model designed to support network security, smartnode infrastructure, and ongoing development.

The economic model combines predictable block rewards, annual halving events, smartnode participation, and a permanent tail emission.

---

# Core Parameters

| Parameter | Value |
|-----------|---------|
| Block Time | 120 Seconds |
| Initial Block Reward | 1,860 KUNO |
| Halving Interval | 262,800 Blocks |
| Smartnode Collateral | 500,000 KUNO |
| Tail Emission | 5 KUNO |

---

# Reward Distribution

Each block reward is distributed according to the following allocation:

| Recipient | Allocation |
|-----------|------------|
| Miners | 40% |
| Smartnodes | 55% |
| Development Fund | 5% |

## Initial Reward Example

Block reward:

```text
1,860 KUNO
```

Distribution:

```text
Miner Reward        744 KUNO
Smartnode Reward  1,023 KUNO
Development Fund     93 KUNO
```

---

# Emission Schedule

KUNO begins with an initial reward of:

```text
1,860 KUNO per block
```

The reward is reduced by 50% every:

```text
262,800 blocks
```

| Period | Block Height Range | Block Reward | Annual Emission | Cumulative Supply | Annual Inflation | Max Smartnodes (`500,000 KUNO`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Year 1** | `1 – 262,800` | `1,860 KUNO` | `488,808,000 KUNO` | `488,808,000 KUNO` | `100.00%` (Genesis) | `977` |
| **Year 2** | `262,801 – 525,600` | `930 KUNO` | `244,404,000 KUNO` | `733,212,000 KUNO` | `50.00%` | `1,466` |
| **Year 3** | `525,601 – 788,400` | `465 KUNO` | `122,202,000 KUNO` | `855,414,000 KUNO` | `16.67%` | `1,710` |
| **Year 4** | `788,401 – 1,051,200` | `232.5 KUNO` | `61,101,000 KUNO` | `916,515,000 KUNO` | `7.14%` | `1,833` |
| **Year 5** | `1,051,201 – 1,314,000` | `116.25 KUNO` | `30,550,500 KUNO` | `947,065,500 KUNO` | `3.33%` | `1,894` |
| **Year 6** | `1,314,001 – 1,576,800` | `58.125 KUNO` | `15,275,250 KUNO` | `962,340,750 KUNO` | `1.61%` | `1,924` |
| **Year 7** | `1,576,801 – 1,839,600` | `29.0625 KUNO` | `7,637,625 KUNO` | `969,978,375 KUNO` | `0.79%` | `1,939` |
| **Year 8** | `1,839,601 – 2,102,400` | `14.53125 KUNO` | `3,818,812.5 KUNO` | `973,797,187.5 KUNO` | `0.39%` | `1,947` |
| **Year 9** | `2,102,401 – 2,365,200` | `7.265625 KUNO` | `1,909,406.25 KUNO` | `975,706,593.75 KUNO` | `0.20%` | `1,951` |
| **Year 10+ (Tail)** | `2,365,201+` | `5 KUNO` | `1,314,000 KUNO` | `~977,020,593.75 KUNO` | `0.13%` (decreasing) | `~1,954` |

## Emission Milestones

```text
Blocks per Day        : 720 blocks
Blocks per Year       : 262,800 blocks
Year 1 Distribution   : ~50.03% of Year 1–10 cumulative supply
Year 5 Distribution   : ~96.93% of Year 1–10 cumulative supply
Tail Activation Block : Block 2,365,201 (Year 10)
```

# Smartnodes

Smartnodes are an important component of the KUNO network.

Smartnode operators provide infrastructure services that support network operation and receive a portion of block rewards.

## Collateral Requirement

```text
500,000 KUNO
```

---

# Development Fund

A fixed allocation of each block reward is reserved for development.

The development fund may be used for:

- Infrastructure maintenance
- Software development
- Documentation
- Security improvements
- Ecosystem growth
- Community initiatives

Current allocation:

```text
5% of every block reward
```

---

# Tail Emission

KUNO implements a permanent tail emission model.

After successive halving events reduce the calculated block reward below 5 KUNO, the network continues issuing:

```text
5 KUNO per block
```

This mechanism helps maintain long-term mining incentives and network security.

---

# Economic Objectives

The KUNO economic model is designed to support:

- Network security
- Sustainable smartnode participation
- Predictable emission
- Transparent reward allocation
- Long-term ecosystem growth

---

# Community Pilot Notice

The KUNO network is currently operating under the Community Pilot program.

Network parameters may evolve through future software upgrades and community feedback.

---

# Disclaimer

This document describes the current economic parameters implemented by KUNO Core.

Nothing contained in this document constitutes financial, investment, legal, or tax advice.

Participation in the KUNO ecosystem involves risk, including software risk, market risk, liquidity risk, and operational risk.
