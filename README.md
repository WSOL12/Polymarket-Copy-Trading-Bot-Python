# Polymarket Trade Mirror Reference System

A reference implementation for automated trade mirroring on the Polymarket prediction market platform. This project demonstrates an asynchronous Python architecture for replicating positions from designated wallet addresses onto a configured proxy wallet.

---

## Overview

The system polls on-chain and API data at configurable intervals, identifies new positions opened by tracked addresses, and submits corresponding orders through the Polymarket CLOB API. It is intended for technical reference and architectural study purposes.

---

## Architecture Summary

- **Asynchronous execution**: Uses Python asyncio for non-blocking I/O and concurrent operations
- **Modular design**: Separation of data fetching, order construction, and execution logic
- **Centralized data layer**: Configuration and persistent state stored under a dedicated `data/` directory
- **Trade aggregation**: Optional batching of multiple small trades within a time window to reduce transaction overhead
- **Tiered multipliers**: Configurable position sizing multipliers based on trade size ranges
- **Multi-trader support**: Independent tracking and mirroring rules for multiple source addresses

---

## Requirements

- Python 3.10 or newer
- MongoDB (local instance or cloud service such as MongoDB Atlas)
- Polygon-compatible wallet with USDC balance and POL for gas
- Polygon RPC endpoint (e.g., via Infura or Alchemy)

---

## Installation

```bash
git clone https://github.com/dexorynLabs/polymarket-copy-trading-bot-v2.0.git
cd polymarket-copy-trading-bot-v2.0

pip install -r requirements.txt

python -m src.scripts.setup.setup
python -m src.scripts.setup.system_status
```

---

## Configuration

Create a `.env` file in the project root with the following variables:

| Variable | Description |
|----------|-------------|
| `USER_ADDRESSES` | Comma-separated wallet addresses to mirror |
| `PROXY_WALLET` | Your Polygon wallet address |
| `PRIVATE_KEY` | Wallet private key (no 0x prefix) |
| `MONGO_URI` | MongoDB connection string |
| `RPC_URL` | Polygon RPC endpoint |
| `USDC_CONTRACT_ADDRESS` | USDC contract on Polygon |
| `CLOB_HTTP_URL` | Polymarket CLOB API base URL |
| `TRADE_MULTIPLIER` | Position size multiplier (default: 1.0) |
| `FETCH_INTERVAL` | Polling interval in seconds (default: 1) |
| `TRADE_AGGREGATION_ENABLED` | Enable trade aggregation (default: false) |
| `TRADE_AGGREGATION_WINDOW_SECONDS` | Aggregation window in seconds (default: 30) |

---

## Project Structure

- `src/` — Core application code
- `data/` — Configuration and runtime data
- `videos/` — Reference and documentation assets

---

## FAQ

**Can any wallet address be used as a source?**  
Yes. Any valid Ethereum/Polygon address can be configured in `USER_ADDRESSES`.

**Does it support all Polymarket markets?**  
The implementation targets standard Polymarket markets; edge cases may require additional handling.

**What happens on transaction failure?**  
Failed transactions are logged. Retry behavior depends on configuration and error type.

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Describe your changes'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## Disclaimer

**Do not run this project in production or with real funds.** This software is provided for educational and reference purposes only. Trading on Polymarket and other prediction markets involves substantial risk of loss. Past results are not indicative of future performance. The authors and contributors assume no liability for any financial losses, damages, or consequences arising from the use of this software. Use at your own risk and only with funds you can afford to lose. If you choose to experiment, do so in a controlled, isolated environment and understand that you bear full responsibility for any outcomes.
