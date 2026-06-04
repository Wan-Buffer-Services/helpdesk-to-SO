# Helpdesk Ticket to Sales Order

> Convert support tickets into sales opportunities — create a new sales order from a helpdesk ticket, or link an existing one, with bi-directional chatter sync and full traceability.

Repository: https://github.com/Wan-Buffer-Services/helpdesk-to-SO.git
Odoo module: `wb_ticket_so`

## Overview

**Helpdesk Ticket to Sales Order** bridges the gap between customer support and sales operations. When a support conversation turns into a sales opportunity, an agent can either spin up a brand-new Sales Order from the ticket or attach the ticket to an existing one — without leaving the ticket form.

Once linked, chatter messages flow between the ticket and the SO automatically and the ticket moves to a dedicated *SO Generated* stage, so support and sales teams share a single, consistent view of the customer.

## Key Features

- **Create new Sales Order** directly from a Helpdesk Ticket (one-click action that opens a pre-filled SO).
- **Link existing Sales Order** via the *Link SO* wizard.
- **Smart buttons** on both the ticket and the SO for one-click navigation between them.
- **Chatter sync**: messages, notes and tracked changes are mirrored between the ticket and the linked sales order.
- **Dedicated "SO Generated" stage** (added by `data/helpdesk_data.xml`) so tickets that produced an SO are visually distinct on the pipeline.
- **Post-install hook** sets up the new stage and any reference data on install.
- **Security**: dedicated ACLs in `security/ir.model.access.csv`.

## Module Info

| | |
|---|---|
| Module | `wb_ticket_so` |
| Display name | Helpdesk Ticket to Sales Order |
| Category | Helpdesk |
| Version | 18.0.1.0.0 |
| License | OPL-1 |
| Depends on | `helpdesk`, `sale_management` |
| Author / Support | Wan Buffer Services — info@wanbuffer.com |

## Installation

1. Clone the repository into your Odoo addons path:
   ```bash
   git clone https://github.com/Wan-Buffer-Services/helpdesk-to-SO.git
   ```
2. Update the apps list and install **Helpdesk Ticket to Sales Order**, or via CLI:
   ```bash
   odoo-bin -c <conf> -d <db> -i wb_ticket_so
   ```
   The first install runs `post_init_hook` to add the *SO Generated* stage and seed configuration.

## Usage

1. Open a Helpdesk Ticket. The form now shows **Create SO** and **Link SO** actions plus a smart button to any linked Sales Order.
2. **Create SO** → opens a new Sales Order with customer and key fields pre-filled from the ticket. Save and proceed as normal.
3. **Link SO** → the *Link SO* wizard lets you pick an existing Sales Order to attach to the ticket.
4. The ticket automatically advances to the **SO Generated** stage.
5. From the Sales Order side, a smart button takes you back to the originating ticket; chatter on either record syncs to the other.

## Support

Wan Buffer Services — https://wanbuffer.com · info@wanbuffer.com · +91 9638442270
