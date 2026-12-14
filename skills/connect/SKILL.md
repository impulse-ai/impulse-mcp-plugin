---
name: connect
description: Check the actual Impulse MCP connection and account without starting model work.
---

# Impulse connect

First check the actual client tool catalog for impulse_auth_status and impulse_get_overview. If unavailable, report the missing MCP connection; never simulate calls or invent responses. Use this client's documented remote MCP configuration and the user's selected endpoint when setup is requested. Preserve other connections and use normal browser OAuth; never request keys or tokens in chat.

Call impulse_auth_status to confirm account and environment, then impulse_get_overview for a read-only connection check. Report observed identity, environment, services and any unavailable evidence. Do not create sessions, train, deploy, predict, cancel or change budgets. Installation alone does not prove authentication or service health.
