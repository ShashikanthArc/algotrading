# Dhan Broker Algo Trading Bot

An end-to-end algorithmic trading bot project using DhanHQ Broker APIs for strategy execution, live market data, order management, risk control, and trade monitoring.

> Disclaimer: This project is for educational and research purposes only. Algo trading involves market risk. Test thoroughly in paper/sandbox mode before using live capital.

---

## Project Objective

This project demonstrates how to build an algo trading bot that connects with Dhan Broker using DhanHQ APIs and automates the following workflow:

- Fetch live market data
- Generate buy/sell signals
- Validate risk rules
- Place orders through DhanHQ
- Track positions and P&L
- Apply stop-loss and target logic
- Log all trades and events
- Monitor bot health

DhanHQ provides REST-like APIs for order execution, portfolio, live market data, and trading integrations. DhanHQ v2 also supports order management, market quotes, live order updates, and forever orders.  
Sources: DhanHQ API docs and official Python SDK. 

---

## High-Level Architecture

```text
                  +----------------------+
                  |      Trader/User     |
                  +----------+-----------+
                             |
                             v
                  +----------------------+
                  |   Strategy Config    |
                  |  YAML / JSON / ENV   |
                  +----------+-----------+
                             |
                             v
+------------------+   +-----+------+   +------------------+
| Market Data Feed |-->| Algo Engine|-->| Risk Management  |
| DhanHQ / Quote   |   | Strategy   |   | Position Sizing  |
+------------------+   +-----+------+   +--------+---------+
                             |                   |
                             v                   v
                      +------+-------------------+------+
                      |        Order Manager            |
                      | Place / Modify / Cancel Orders  |
                      +---------------+-----------------+
                                      |
                                      v
                            +---------+----------+
                            |    DhanHQ Broker   |
                            |   REST API / SDK   |
                            +---------+----------+
                                      |
                                      v
                      +---------------+----------------+
                      | Tradebook / Orderbook / P&L    |
                      +---------------+----------------+
                                      |
                                      v
                      +---------------+----------------+
                      | Logs / Alerts / Dashboard      |
                      | CSV / DB / Telegram / Email    |
                      +--------------------------------+
