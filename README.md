# Hi, I'm Olusola 👋

I'm the MD/CEO of Dayspring Consult Limited, building cloud telephony and customer experience software in Nigeria.

## What I'm building: SpringCX

**SpringCX** is a multi-tenant, omnichannel cloud contact center for African businesses. Voice, email, web chat, SMS and social messaging come together in one agent workspace.

🔗 **Product:** [springcx.com.ng](https://springcx.com.ng)

### What it does

| Area | Capability |
|---|---|
| Unified inbox | Customer conversations across channels, transfers and canned responses |
| Voice | Browser softphone, inbound routing, queues, call records and recordings |
| Messaging | Email-to-ticket, web chat, SMS, WhatsApp, Facebook, Instagram and X |
| Service management | Ticketing, auto-assignment, SLAs and automations |
| Customer context | Contacts with caller recognition, knowledge base |
| Reporting | Dashboards, queue monitoring and call reports |
| AI (Enterprise plan) | Ticket routing, insights and call transcription |
| Billing | Per-seat subscriptions and usage wallet in Naira |

### Architecture at a glance

```mermaid
flowchart LR
  C[Web app, PWA and chat widget] --> B[Backend: auth, database, serverless functions]
  C <-->|WebRTC voice| P[FusionPBX and SIP trunks]
  B <--> P
  B <--> M[Email, SMS and social channels]
  B <--> Y[Payments]
```

### Tech stack

- **Front end:** React, TypeScript, Vite, Tailwind CSS
- **Backend:** Supabase (PostgreSQL with row-level security, Auth, Storage, Deno Edge Functions)
- **Telephony:** FusionPBX, SIP, WebRTC (JsSIP)
- **Mobile:** Installable web app with push notifications

## Other work

- [SpringCX Lite](https://github.com/voipspring/springcx-lite): on-premise CRM with call pop-ups and ticketing for Issabel
- [Telephony and CX projects](https://github.com/voipspring/telephony-cx-projects): cloud PBX, IVR and unified communications deployments

## About the source code

SpringCX is a proprietary product, so its source code is private. I'm happy to give accelerator and investor reviewers a live demo or a guided code walkthrough on request.

## Contact

📧 olusola@dayspring.ng
