# TL Alice: Architecture and Product Notes

## Context

Truck Lagbe is a truck-booking marketplace in Bangladesh. Its support team handles conversations from truck owners and shippers across WhatsApp and Messenger. TL Alice replicates the commercial support platform the team uses (MyAlice, now Revora) as an owned system, matching its structure so agents keep their workflow.

Reference model observed in the incumbent system: 13 roles, 58 permissions, 32 members, with an Owner and Admins (no Super Admin tier). TL Alice keeps the same permission model and adds a Super Admin for the product owner, holding 58 of 58 permissions with the ability to change any member's role.

## Core surfaces

### Inbox
- Unified queue for WhatsApp and Messenger conversations
- Conversation view with customer context beside the thread
- Assignment, status, and priority handling per conversation

### Tickets
- Tickets linked to conversations, with full activity history
- Ticket fields designed to sync with internal systems (the production pain point that motivated this work: ticket IDs and fields failing to sync between the vendor tool and internal data)
- Search and filtering for supervisors

### Roles and permissions
- 13 roles across agent, supervisor, and admin tiers
- 58 granular permissions (view, assign, reply, close, export, manage members, manage integrations, and so on)
- Member management: invite, change role, deactivate

### Webhooks and API
- Outbound webhooks for ticket lifecycle events
- API surface for creating and updating tickets from internal systems
- Designed so trip and payment systems can attach context to a ticket automatically

### Data Lab
- Reporting over operational datasets (300,000+ trip/ticket records in the real context), kept separate from chat tickets
- Built for operational questions: volume by issue type, resolution patterns, repeat contacts

## Going live: requirements and limits

The prototype is not connected to real channels. Production requires:

1. **Meta app approval** for WhatsApp Business Platform and Messenger access
2. **Facebook Page admin access** for the Truck Lagbe Page
3. **A WhatsApp Business number** and its access token
4. Webhook endpoints reachable by Meta, with signature verification
5. Data migration plan for existing tickets and customer history

Until those are in place, TL Alice is a faithful, clickable model of the product: every screen and permission behaves as designed, with sample data.

## Design decisions

- **Mirror the incumbent UI.** Support agents work fast; a familiar layout protects response times during any migration.
- **Permissions before features.** Customer conversations are sensitive; the role model was built first and every surface respects it.
- **Sync is a feature.** The original production issue was ticket data not syncing; TL Alice treats internal-system sync (IDs, fields, webhooks) as a first-class requirement, not an integration afterthought.

---

Built by **Yeasin Ahammed**, Product Manager, Dhaka.
