# Boneyard — Tier-2 Architecture Spec

## Overview

Boneyard is a memorial platform and revival marketplace for failed, abandoned, and rugged crypto projects. Users can inter "dead" tokens in the Boneyard, stake $BONE to attempt revivals, and collect commemorative NFTs representing crypto history.

**Token:** $BONE (bonding curve via apps.fun SDK)

## Core Mechanics

### 1. Interment System
- **Submit Dead Projects**: Anyone can inter a "dead" token by providing contract address + proof of death (zero liquidity, rugged, abandoned >90 days)
- **Memorial Creation**: Each interment creates a "Grave" NFT with project metadata, cause of death, peak market cap, and epitaph
- **Verification**: Community validators stake $BONE to verify death claims (earn fees for accurate calls, slashed for false claims)

### 2. Revival Auctions
- **Stake to Revive**: Users can stake $BONE on dead projects they believe could be revived
- **Revival Threshold**: If staking reaches 10x the project's final market cap, revival auction begins
- **Auction Mechanics**: 
  - 72-hour Dutch auction for revival rights
  - Winner gets rights to relaunch under original brand (if abandoned) or fork rights (if rugged)
  - Original holders get airdrop allocation proportional to their losses

### 3. Necromancer System (Tier Gating)
| Tier | $BONE Required | Perks |
|------|---------------|-------|
| **Mourner** | 0 | View cemetery, basic memorials |
| **Gravedigger** | 1,000 | Submit interments, vote on verifications |
| **Undertaker** | 10,000 | Early access to revival auctions, +10% stake weight |
| **Necromancer** | 100,000 | Propose revivals, governance votes, exclusive bone artifacts |
| **Lich King** | 1,000,000 | Veto power on revivals, custom mausoleum, founding member status |

### 4. Collectibles & Artifacts
- **Grave NFTs**: Unique memorial for each interred project (tradeable)
- **Bone Artifacts**: Limited edition relics from notable deaths (e.g., "Luna's Final Breath", "FTX Tombstone")
- **Resurrection Certificates**: Proof of participation in successful revivals
- **Mausoleum Badges**: Earned by validators with 95%+ accuracy

## Revenue Model

| Stream | Split |
|--------|-------|
| Interment Fees | 1% of historical peak MC (max 1000 $BONE) |
| Revival Auction | 5% platform fee |
| Grave NFT Sales | 10% royalties |
| Artifact Drops | 100% to treasury |

## Technical Architecture

### Smart Contracts (Solana)
```
boneyard-program/
├── src/
│   ├── lib.rs              # Program entrypoint
│   ├── state/
│   │   ├── grave.rs        # Grave account structure
│   │   ├── revival.rs      # Revival auction state
│   │   └── validator.rs    # Validator staking
│   ├── instructions/
│   │   ├── inter.rs        # Create grave
│   │   ├── verify.rs       # Validate death
│   │   ├── stake.rs        # Revival staking
│   │   └── auction.rs      # Dutch auction logic
│   └── utils/
│       └── death_proof.rs  # On-chain death verification
```

### Frontend (Next.js)
```
frontend/
├── pages/
│   ├── cemetery/           # Browse graves
│   ├── inter/              # Submit dead project
│   ├── revivals/           # Active revival auctions
│   └── artifacts/          # NFT marketplace
├── components/
│   ├── GraveCard.tsx       # Memorial display
│   ├── RevivalMeter.tsx    # Staking progress
│   └── DeathCertificate.tsx
```

## Death Verification Criteria

A project qualifies as "dead" if ANY of:
1. **Liquidity Death**: <$100 liquidity for 30+ days
2. **Rug Pull**: Confirmed dev wallet drain >80% supply
3. **Abandonment**: No commits, tweets, or activity for 90+ days
4. **Community Death**: Discord/Telegram deleted or <10 active members

## Game Modes

### 1. Cemetery Tours
- Guided tours of famous crypto deaths
- Educational content on what went wrong
- Earn $BONE for completing tours

### 2. Grave Robbing (PvP)
- Stake against other users on death predictions
- Predict which projects will die within 30 days
- Winner takes loser's stake (minus 5% platform fee)

### 3. Séance Sessions
- Weekly community votes on which dead project deserves revival
- Top voted projects get promotional boost in revival queue
- Participants earn Séance NFTs

## Anti-Gaming Measures

- **Sybil Prevention**: Wallet age and activity requirements for validators
- **False Death Penalty**: 50% stake slash for incorrect death claims
- **Revival Cooldown**: 90-day lockup for revival auction winners
- **Manipulation Detection**: ML model flags suspicious interment patterns

## Market Opportunity

- 90%+ of crypto tokens eventually fail
- ~$100B+ in "dead" market cap across chains
- Growing interest in crypto history/archaeology
- No existing platform dedicated to memorializing/reviving dead projects

## Success Metrics

| Metric | 3 Month Target | 6 Month Target |
|--------|---------------|----------------|
| Interred Projects | 1,000 | 10,000 |
| Total Staked $BONE | $1M | $10M |
| Successful Revivals | 5 | 25 |
| Daily Active Users | 500 | 5,000 |
| Grave NFT Volume | $100K | $1M |

## Viral Mechanics

1. **Share Your Losses**: "I lost $X on [project]. Pour one out." social cards
2. **Grave Visits**: Track and display who visited your grave
3. **Revival Celebrations**: Fireworks animation when project successfully revives
4. **Death Prediction Leaderboard**: Public rankings for accurate death calls

## Integration Points

- **DexScreener**: Auto-detect liquidity deaths
- **Twitter**: Death announcements, revival alerts
- **apps.fun SDK**: Bonding curve, tier gating, fee distribution
- **Solana NFT Standard**: Grave NFTs, Artifacts

## Roadmap

### Phase 1: Cemetery (Week 1-2)
- Core interment flow
- Basic grave display
- $BONE token launch

### Phase 2: Verification (Week 3-4)
- Validator staking
- Death proof system
- Grave NFT minting

### Phase 3: Revivals (Week 5-6)
- Staking for revival
- Dutch auction system
- Airdrop distribution

### Phase 4: Gamification (Week 7-8)
- Grave Robbing PvP
- Séance Sessions
- Artifact drops
