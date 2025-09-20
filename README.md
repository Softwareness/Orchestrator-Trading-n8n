We are designing a social trading system where we pull trading information from Telegram groups which contains human text about trading. These can be clear signals but also very messy and reply to older messages, images with trading information. These messages we need to use a llm for to extract the trading information. We have build some custom MCP Servers Which we can use as tools in the n8n agents.

We have a MetaApi MPC Server:
/metaapi-mcp-server-specifications.json

We have a Telegram MCP server:
/telegram-mcp-server-specifications.json

We have multiple Telegram Channels which we want to automate the trading in a signle flow.
1. Golden Chicken Trades, this one we can use to send trading signals ourself for testing
2. GHP 🦁 VIP-PLUS-JACKPOT 🇳🇱 FX, this one contains lots of trading information and guidence from a very professional trader with extreme good winrate trading Gold and Bitcoin
3. GoldSignals.io 🥇 VIP (Swing), high quality Gold trading signals in a very clear format
4. GoldSignals.io 🏅 VIP (Intraday), also high quality signals for trading Gold
5. M15 Signals Premium, High quality long swing trades in very clear format and even 100% winrate on TP1
6. ROYAL GOLD SIGNALS UNLIMITED, hig quality trades with set and forget possible trade configuration

For each of these gignal providers we need a separate n8n AI Agent with custom systemprompt to manage the trades.
We have a signle webhook in n8n which receives a payload for each message sent to Telegram.
Example of the payload:
/telegram-monitor-payload-example.json

A switch node is used to filter the telegram payload channel_id so we can create multiple AI agento for each signal provider.