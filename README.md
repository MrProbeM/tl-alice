# TL Alice — Ticketing Management System

A ticketing management system built for **Truck Lagbe**, Bangladesh's truck-booking platform: a customer support inbox where every WhatsApp and Messenger conversation becomes a trackable ticket. It is modelled feature-for-feature on the commercial tool the support team uses daily (MyAlice, now Revora), so the team can run support on a system it owns.

The working prototype runs as a hosted app with a server layer (accounts, roles, saved tickets), so it cannot be exported to a single HTML file. This repository documents the product: what it does, how it is structured, and what going live requires. See `docs/architecture.md` for the detailed design.

## Why build it

Support is where a logistics marketplace wins or loses trust: a truck owner whose payment or trip issue sits unanswered stops booking. Owning the support stack means ticket data, response workflows, and reporting can be shaped around Truck Lagbe's own operations (trips, challans, payments, ratings) instead of a generic vendor's roadmap.

## What it does

- **Unified inbox**: customer conversations from WhatsApp and Messenger in one queue
- **Ticketing**: every conversation becomes a trackable ticket with status, priority, assignee, and history
- **Login and roles**: role-based access modelled on the real system (13 roles, 58 permissions, 32 members); the product owner holds Super Admin with full permission control and can change any member's role
- **Webhooks and API**: events out to internal systems, so ticket changes can sync with trip and payment data
- **Data Lab**: a reporting surface over operational data (the real deployment context holds 300,000+ trip/ticket records), separate from chat tickets
- **Familiar design**: the interface deliberately mirrors the tool agents already know, so adoption needs no retraining

## Product approach

- **Parity first, then improve**: replicate the daily workflow exactly, then layer Truck Lagbe-specific context (trip, payment, and rating data beside the conversation) on top.
- **Permissions as a product surface**: who can see, assign, close, and export is modelled explicitly, because support data is customer data.
- **Honest limits**: the prototype is not live. Going live needs Meta app approval, Facebook Page admin access, and a WhatsApp Business number with its access token.

## Status

Interactive prototype complete: inbox, tickets, roles and permissions, webhooks/API surface, Data Lab. Next milestone is the Meta/WhatsApp integration path to production.

---

Built by **Yeasin Ahammed**, Product Manager, Dhaka.
[yeasinahammed.com](https://yeasinahammed.com) · [LinkedIn](https://www.linkedin.com/in/yeasin-ahammed)
