---
name: inventree-ilovepurchasing
author: LancasterAgentic
license: MIT
open_source: true
stable: true
maintained: true
pypi: false
github: https://github.com/LancasterAgentic/inventree-ilovepurchasing
issue_tracker: https://github.com/LancasterAgentic/inventree-ilovepurchasing/issues
website: https://ilovepurchasing.com/purchasing/inventree
categories:
    - AI
    - Reporting
tags:
    - purchasing
    - forecasting
    - procurement
    - mcp
    - inventory
---

I Love Purchasing Connector for InvenTree

Connects InvenTree parts, stock levels, suppliers, and purchase orders to [I Love Purchasing](https://ilovepurchasing.com/purchasing/inventree) (by Lancaster Agentic LLC) for deterministic demand forecasting, safety stock, supplier lead times, reorder proposals, and remote MCP workflows in ChatGPT, Claude, Microsoft Copilot, or Cursor.

## Features

- Reads InvenTree parts, stock on hand, suppliers, and open purchase orders via your own InvenTree API token
- Calculates reorder quantities accounting for seasonality, vendor lead times, safety stock, and incoming POs
- Creates draft purchase orders in InvenTree on explicit buyer approval
- Supports per-person workspace permissions (Off, Read-Only, or Read & Write) and remote Streamable HTTP MCP (https://api.ilovepurchasing.com/mcp)

## Installation

Install directly from GitHub in your InvenTree Python environment:

```bash
pip install git+https://github.com/LancasterAgentic/inventree-ilovepurchasing.git
```

Or enter git+https://github.com/LancasterAgentic/inventree-ilovepurchasing.git in the InvenTree **Admin Center -> Plugins -> Install Plugin** dialog.

## Documentation

Refer to the [plugin repository](https://github.com/LancasterAgentic/inventree-ilovepurchasing) and the [InvenTree purchasing guide](https://ilovepurchasing.com/how-to-run-purchasing-in-inventree) for setup details.
