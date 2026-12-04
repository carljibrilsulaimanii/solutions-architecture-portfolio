# Systems & Integration Architecture

**C. Jibril Sulaiman II** · [jibrilsulaiman.com](https://jibrilsulaiman.com)

<sub>Design archive, 2011 to 2026 · organized for solutions architecture roles</sub>

Original architecture work across three companies and fifteen years: a financial education company's revenue platform (HubSpot, Stripe, community, SMS and ad integrations, current), the Incluzion jobs and community platform (job imports, n8n automation, Amazon Comprehend text classification, a Twitter Spaces discovery bot and a paid Twitter audio bot), and the Pay Cell Systems prepaid payments platform (IVR, kiosk, distributor network). Each record states the problem, the design decisions, the patterns it demonstrates, and a talking point for interviews. Original diagrams are shown where they exist, and revenue platform records link to the public code.

**29** systems documented · **36** original diagrams · **AWS** Certified Solutions Architect, Associate

**View the rendered page:** open [`index.html`](index.html), or the GitHub Pages site if enabled for this repo.

## Table of contents

- [Pattern coverage](#pattern-coverage)
  - [Pattern references](#pattern-references)
- [Revenue systems for a financial education company](#revenue-systems-for-a-financial-education-company)
  - [Domain 1 · Data model, revenue & attribution](#domain-1--data-model-revenue--attribution)
    - [HubSpot Revenue Data Model](#hubspot-revenue-data-model)
    - [Stripe Revenue Mirror & Payment Routing](#stripe-revenue-mirror--payment-routing)
    - [Conversion Attribution Pipeline](#conversion-attribution-pipeline)
  - [Domain 2 · Funnel engine & member lifecycle](#domain-2--funnel-engine--member-lifecycle)
    - [Free Class Engine](#free-class-engine)
    - [Member Lifecycle & Retention](#member-lifecycle--retention)
  - [Domain 3 · Conversations, sales routing & AI agents](#domain-3--conversations-sales-routing--ai-agents)
    - [Sales Routing & Conversations](#sales-routing--conversations)
    - [Conversational AI & Knowledge Pipeline](#conversational-ai--knowledge-pipeline)
  - [Domain 4 · Platform operations & migration](#domain-4--platform-operations--migration)
    - [Email Infrastructure Re-architecture](#email-infrastructure-re-architecture)
    - [CRM Consolidation & Platform Migration](#crm-consolidation--platform-migration)
  - [Independent build · Sept 2026](#independent-build--sept-2026)
    - [Salesforce Referral-to-Delivery](#salesforce-referral-to-delivery)
- [Incluzion (Spendwith Corp) and client systems](#incluzion-spendwith-corp-and-client-systems)
  - [Domain 1 · Data integration](#domain-1--data-integration)
    - [ATS Translator API](#ats-translator-api)
    - [Job Import Pipeline](#job-import-pipeline)
    - [Getro Job Import Workflow](#getro-job-import-workflow)
    - [Remote-Jobs Signal Pipeline](#remote-jobs-signal-pipeline)
  - [Domain 2 · Platform architecture](#domain-2--platform-architecture)
    - [Incluzion Platform Map](#incluzion-platform-map)
    - [Self-Hosted n8n Platform](#self-hosted-n8n-platform)
    - [Twitter Spaces Discovery Bot](#twitter-spaces-discovery-bot)
    - [SpaceDownloadr](#spacedownloadr)
    - [Community & Social Publishing](#community--social-publishing)
  - [Domain 3 · Product specification](#domain-3--product-specification)
    - [Split Placement Network](#split-placement-network)
  - [Domain 4 · Revenue architecture](#domain-4--revenue-architecture)
    - [Segmented GTM Funnel](#segmented-gtm-funnel)
  - [Domain 5 · Lifecycle automation](#domain-5--lifecycle-automation)
    - [Speed-to-Lead Automation](#speed-to-lead-automation)
  - [Domain 6 · Operating model](#domain-6--operating-model)
    - [Incluzion Operating Model](#incluzion-operating-model)
- [Pay Cell Systems Inc.: prepaid wireless payments](#pay-cell-systems-inc-prepaid-wireless-payments)
  - [Domain A · Multi-party platform & revenue architecture](#domain-a--multi-party-platform--revenue-architecture)
    - [Cell Pay Distribution Platform](#cell-pay-distribution-platform)
  - [Domain B · Payment channels](#domain-b--payment-channels)
    - [Pay-by-Phone IVR](#pay-by-phone-ivr)
    - [Self-Service Payment Kiosk](#self-service-payment-kiosk)
    - [Fulfillment & Card Authentication](#fulfillment--card-authentication)
  - [Domain C · Early product design](#domain-c--early-product-design)
    - [Dealer Portal Roadmap](#dealer-portal-roadmap)
    - [Feature Marketplace Sketch](#feature-marketplace-sketch)
- [Held back from the portfolio](#held-back-from-the-portfolio)

## Pattern coverage

Which architecture patterns each diagram shows. A filled dot means the pattern is the core of the design; a ring means it appears as a supporting element.

| Diagram | Payment processing | Schema normalization | API / webhook integration | Idempotent import & dedupe | Multi-tenant / white label | Event-driven automation | Marketplace roles & UX | Monetization model |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Financial education company · Sept 2025 to present** | | | | | | | | |
| [HubSpot Revenue Data Model](#hubspot-revenue-data-model) | ○ | ● | ○ | ● |  |  |  | ○ |
| [Stripe Revenue Mirror & Routing](#stripe-revenue-mirror--payment-routing) | ● | ○ | ● | ● |  | ● |  | ● |
| [Conversion Attribution Pipeline](#conversion-attribution-pipeline) | ○ | ○ | ● | ● |  | ● |  |  |
| [Free Class Engine](#free-class-engine) |  |  | ○ |  | ● | ● |  | ○ |
| [Member Lifecycle & Retention](#member-lifecycle--retention) | ● |  | ● | ○ |  | ● |  | ○ |
| [Sales Routing & Conversations](#sales-routing--conversations) |  |  | ● |  |  | ● |  |  |
| [Conversational AI & Knowledge](#conversational-ai--knowledge-pipeline) |  | ○ | ● |  |  | ● |  |  |
| [Email Infrastructure](#email-infrastructure-re-architecture) |  |  | ○ |  | ○ | ○ |  |  |
| [CRM Consolidation & Migration](#crm-consolidation--platform-migration) |  | ● | ● | ● |  |  |  |  |
| [Salesforce Referral-to-Delivery](#salesforce-referral-to-delivery) |  | ○ | ● |  |  | ● | ○ |  |
| **Incluzion and client work · c. 2019–2022** | | | | | | | | |
| [ATS Translator API](#ats-translator-api) |  | ● | ● |  |  |  |  |  |
| [Job Import Pipeline](#job-import-pipeline) |  | ○ | ● | ● | ● |  |  |  |
| [Getro Job Import Workflow](#getro-job-import-workflow) |  | ○ | ● | ● |  |  |  |  |
| [Remote-Jobs Signal Pipeline](#remote-jobs-signal-pipeline) |  | ○ | ● | ● |  | ● |  |  |
| [Incluzion Platform Map](#incluzion-platform-map) |  |  | ● | ○ |  | ● | ○ | ○ |
| [Self-Hosted n8n Platform](#self-hosted-n8n-platform) |  |  | ● | ○ |  | ● |  |  |
| [Twitter Spaces Discovery Bot](#twitter-spaces-discovery-bot) |  |  | ● |  |  | ● |  |  |
| [SpaceDownloadr](#spacedownloadr) | ○ |  | ● | ○ |  | ● |  | ● |
| [Community & Social Publishing](#community--social-publishing) |  |  | ● | ○ |  | ● |  |  |
| [Split Placement Network](#split-placement-network) |  |  |  |  |  |  | ● | ○ |
| [Segmented GTM Funnel](#segmented-gtm-funnel) |  |  |  |  | ● |  |  | ● |
| [Speed-to-Lead Automation](#speed-to-lead-automation) |  |  | ○ |  |  | ● |  |  |
| [Incluzion Operating Model](#incluzion-operating-model) |  |  | ○ |  |  |  | ○ |  |
| **Pay Cell Systems Inc. · c. 2011–2014** | | | | | | | | |
| [Cell Pay Distribution Platform](#cell-pay-distribution-platform) | ● |  | ● |  | ● |  | ○ | ● |
| [Pay-by-Phone IVR](#pay-by-phone-ivr) | ● | ○ | ● |  | ● | ● |  | ○ |
| [Self-Service Payment Kiosk](#self-service-payment-kiosk) | ● |  | ● |  |  | ● |  | ○ |
| [Fulfillment & Card Authentication](#fulfillment--card-authentication) | ● |  | ● |  |  | ● |  |  |
| [Dealer Portal Roadmap](#dealer-portal-roadmap) | ○ |  | ○ |  | ○ |  | ○ | ● |
| [Feature Marketplace Sketch](#feature-marketplace-sketch) | ○ |  | ○ |  |  | ● | ● |  |

### Pattern references

What each diagram contributes to a pattern. A filled dot is a core example; a ring is a supporting one. Open a pattern to see its examples.

<details>
<summary><b>Payment processing</b> (6 core, 5 supporting)</summary>

- ● [Stripe Revenue Mirror & Payment Routing](#stripe-revenue-mirror--payment-routing): Every Stripe payment, test charge and \$0 checkout becomes a CRM record
- ● [Member Lifecycle & Retention](#member-lifecycle--retention): Failed-payment recovery by decline reason, with the member's own invoice link
- ● [Cell Pay Distribution Platform](#cell-pay-distribution-platform): Card payments settle to the merchant of record, separate from airtime
- ● [Pay-by-Phone IVR](#pay-by-phone-ivr): Card payment by phone through Authorize.net
- ● [Self-Service Payment Kiosk](#self-service-payment-kiosk): Card swipe and cash payments at an unattended screen
- ● [Fulfillment & Card Authentication](#fulfillment--card-authentication): 3-D Secure check before the back-end payment call
- ○ [HubSpot Revenue Data Model](#hubspot-revenue-data-model): Stripe payment and subscription mirrors as CRM objects
- ○ [Conversion Attribution Pipeline](#conversion-attribution-pipeline): Stripe Payment Links carry the campaign through checkout
- ○ [SpaceDownloadr](#spacedownloadr): Single purchases and passes through Easy Digital Downloads and PayPal
- ○ [Dealer Portal Roadmap](#dealer-portal-roadmap): Point-of-sale system for activations and airtime, scoped
- ○ [Feature Marketplace Sketch](#feature-marketplace-sketch): Buyer payment held in escrow until the work is complete

</details>

<details>
<summary><b>Schema normalization</b> (3 core, 8 supporting)</summary>

- ● [HubSpot Revenue Data Model](#hubspot-revenue-data-model): Nine custom objects and one class_session join key
- ● [CRM Consolidation & Platform Migration](#crm-consolidation--platform-migration): Three contact databases mapped into one, tag by tag
- ● [ATS Translator API](#ats-translator-api): Seven job formats mapped to one canonical job
- ○ [Stripe Revenue Mirror & Payment Routing](#stripe-revenue-mirror--payment-routing): One payment object adds product, revenue type and session fields
- ○ [Conversion Attribution Pipeline](#conversion-attribution-pipeline): One set of campaign fields, hashed correctly for Meta and Google
- ○ [Conversational AI & Knowledge Pipeline](#conversational-ai--knowledge-pipeline): Calls and videos cleaned into one knowledge-base format
- ○ [Salesforce Referral-to-Delivery](#salesforce-referral-to-delivery): Prospects, clients, partners and competitors as account record types
- ○ [Job Import Pipeline](#job-import-pipeline): One job record shape with owner, company and source flags
- ○ [Getro Job Import Workflow](#getro-job-import-workflow): Board data parsed into single jobs with one shape
- ○ [Remote-Jobs Signal Pipeline](#remote-jobs-signal-pipeline): Search results reshaped to a fixed set of fields
- ○ [Pay-by-Phone IVR](#pay-by-phone-ivr): One call-detail record per call

</details>

<details>
<summary><b>API / webhook integration</b> (20 core, 7 supporting)</summary>

- ● [Stripe Revenue Mirror & Payment Routing](#stripe-revenue-mirror--payment-routing): Stripe webhooks post straight into HubSpot workflows
- ● [Conversion Attribution Pipeline](#conversion-attribution-pipeline): Server-side events to the Meta and Google Ads APIs
- ● [Member Lifecycle & Retention](#member-lifecycle--retention): One router for Mighty Networks webhooks, plus Stripe events
- ● [Sales Routing & Conversations](#sales-routing--conversations): AI agent books through HubSpot; two-way DM sync
- ● [Conversational AI & Knowledge Pipeline](#conversational-ai--knowledge-pipeline): Transcription APIs, and Claude connected by MCP and Graph API
- ● [CRM Consolidation & Platform Migration](#crm-consolidation--platform-migration): Resumable script for an API with no bulk delete
- ● [Salesforce Referral-to-Delivery](#salesforce-referral-to-delivery): Web-to-Lead referral form
- ● [ATS Translator API](#ats-translator-api): One adapter per applicant tracking system
- ● [Job Import Pipeline](#job-import-pipeline): Getro and JobSpikr integrations into WordPress
- ● [Getro Job Import Workflow](#getro-job-import-workflow): Fetch, classify and POST each job to the site endpoint
- ● [Remote-Jobs Signal Pipeline](#remote-jobs-signal-pipeline): Twitter, Nimble, MonkeyLearn and Amazon Comprehend
- ● [Incluzion Platform Map](#incluzion-platform-map): Extension to CRM to job API, with the URL written back
- ● [Self-Hosted n8n Platform](#self-hosted-n8n-platform): Webhook-chained workflows and n8n's own executions API
- ● [Twitter Spaces Discovery Bot](#twitter-spaces-discovery-bot): Twitter Spaces lookups, webhook-chained workflows and MySQL
- ● [SpaceDownloadr](#spacedownloadr): Twitter lookups and a downloader endpoint
- ● [Community & Social Publishing](#community--social-publishing): Twitter, MonkeyLearn, WordPress and LinkedIn APIs
- ● [Cell Pay Distribution Platform](#cell-pay-distribution-platform): Gateway and airtime API credentials supplied per partner
- ● [Pay-by-Phone IVR](#pay-by-phone-ivr): Airtime bought by XML request to the distributor
- ● [Self-Service Payment Kiosk](#self-service-payment-kiosk): Authorize.net, airtime and SMS services shared with the IVR
- ● [Fulfillment & Card Authentication](#fulfillment--card-authentication): Payment gateway service and card-authentication lookup
- ○ [HubSpot Revenue Data Model](#hubspot-revenue-data-model): Cross-platform IDs so each system finds the same person
- ○ [Free Class Engine](#free-class-engine): SlickText campaigns and lists created by API
- ○ [Email Infrastructure Re-architecture](#email-infrastructure-re-architecture): Mailgun delivery webhooks rebuilt into the CRM
- ○ [Speed-to-Lead Automation](#speed-to-lead-automation): SMS, email and booking steps in one workflow
- ○ [Incluzion Operating Model](#incluzion-operating-model): Fiverr profile import feeds a profile and post creation API
- ○ [Dealer Portal Roadmap](#dealer-portal-roadmap): Number and PIN validators sold in bulk, scoped
- ○ [Feature Marketplace Sketch](#feature-marketplace-sketch): Twitter messages and Dropbox delivery

</details>

<details>
<summary><b>Idempotent import &amp; dedupe</b> (7 core, 5 supporting)</summary>

- ● [HubSpot Revenue Data Model](#hubspot-revenue-data-model): One join key and cross-platform IDs tie records to one person and class
- ● [Stripe Revenue Mirror & Payment Routing](#stripe-revenue-mirror--payment-routing): Unique test key, so retried events update instead of duplicating
- ● [Conversion Attribution Pipeline](#conversion-attribution-pipeline): One event per settled payment, one per lead
- ● [CRM Consolidation & Platform Migration](#crm-consolidation--platform-migration): Three lists deduplicated to 520K+ contacts
- ● [Job Import Pipeline](#job-import-pipeline): Company name plus Getro ID as the match key
- ● [Getro Job Import Workflow](#getro-job-import-workflow): The endpoint refuses a job it already holds
- ● [Remote-Jobs Signal Pipeline](#remote-jobs-signal-pipeline): Sheet and CRM lookups drop repeats before classification
- ○ [Member Lifecycle & Retention](#member-lifecycle--retention): Only changed dates are pushed, using an hourly diff hash
- ○ [Incluzion Platform Map](#incluzion-platform-map): Contact ID and status logged for every import
- ○ [Self-Hosted n8n Platform](#self-hosted-n8n-platform): Overlap guard stops a second run of the same work
- ○ [SpaceDownloadr](#spacedownloadr): MySQL check for an existing Space ID
- ○ [Community & Social Publishing](#community--social-publishing): A function keeps only new tweets

</details>

<details>
<summary><b>Multi-tenant / white label</b> (5 core, 2 supporting)</summary>

- ● [Free Class Engine](#free-class-engine): One configuration record per class, across five subdomains
- ● [Job Import Pipeline](#job-import-pipeline): White-label board per customer
- ● [Segmented GTM Funnel](#segmented-gtm-funnel): White-label board packaged by segment
- ● [Cell Pay Distribution Platform](#cell-pay-distribution-platform): Branded sign-up, domain, hotline and admin panel per distributor and retailer
- ● [Pay-by-Phone IVR](#pay-by-phone-ivr): Fees, credentials and support number set per company
- ○ [Email Infrastructure Re-architecture](#email-infrastructure-re-architecture): Separate sending subdomains keep marketing away from corporate mail
- ○ [Dealer Portal Roadmap](#dealer-portal-roadmap): White-label options for IVR and call center

</details>

<details>
<summary><b>Event-driven automation</b> (18 core, 1 supporting)</summary>

- ● [Stripe Revenue Mirror & Payment Routing](#stripe-revenue-mirror--payment-routing): A master router sends buyers to the right fulfillment workflow
- ● [Conversion Attribution Pipeline](#conversion-attribution-pipeline): A settled payment or lead triggers the ad-platform event
- ● [Free Class Engine](#free-class-engine): Registration, attendance and replay each start their own nurture
- ● [Member Lifecycle & Retention](#member-lifecycle--retention): Joins, cancellations and failed charges each start a sequence
- ● [Sales Routing & Conversations](#sales-routing--conversations): Booking triggers lead classification and message cadence
- ● [Conversational AI & Knowledge Pipeline](#conversational-ai--knowledge-pipeline): Agent answers inbound messages and goes quiet when a rep replies
- ● [Salesforce Referral-to-Delivery](#salesforce-referral-to-delivery): Closed Won triggers a Flow that creates the project
- ● [Remote-Jobs Signal Pipeline](#remote-jobs-signal-pipeline): Scheduled searches start each run, with an overlap guard
- ● [Incluzion Platform Map](#incluzion-platform-map): A captured post starts the listing, write-back and reply
- ● [Self-Hosted n8n Platform](#self-hosted-n8n-platform): Schedules and webhooks start every run
- ● [Twitter Spaces Discovery Bot](#twitter-spaces-discovery-bot): Eight workflows start each other by webhook
- ● [SpaceDownloadr](#spacedownloadr): A tagged tweet starts the download request
- ● [Community & Social Publishing](#community--social-publishing): Schedules start each publishing flow
- ● [Speed-to-Lead Automation](#speed-to-lead-automation): Opt-in, booking and confirmation each start a branch
- ● [Pay-by-Phone IVR](#pay-by-phone-ivr): A hangup after choosing an amount triggers a recovery text
- ● [Self-Service Payment Kiosk](#self-service-payment-kiosk): Card-reader events and timeouts drive the screen
- ● [Fulfillment & Card Authentication](#fulfillment--card-authentication): Each call outcome sends its own email
- ● [Feature Marketplace Sketch](#feature-marketplace-sketch): Sign-ups and deliveries announced by tweet
- ○ [Email Infrastructure Re-architecture](#email-infrastructure-re-architecture): Delivery webhooks update the CRM

</details>

<details>
<summary><b>Marketplace roles &amp; UX</b> (2 core, 5 supporting)</summary>

- ● [Split Placement Network](#split-placement-network): Two recruiter roles see different views of one job
- ● [Feature Marketplace Sketch](#feature-marketplace-sketch): Separate buyer and seller sign-ups
- ○ [Salesforce Referral-to-Delivery](#salesforce-referral-to-delivery): Referring partners captured as their own account type
- ○ [Incluzion Platform Map](#incluzion-platform-map): Freelance RFPs with hours tracking
- ○ [Incluzion Operating Model](#incluzion-operating-model): Who owns each product surface
- ○ [Cell Pay Distribution Platform](#cell-pay-distribution-platform): Distributor, retailer and subscriber each have a flow
- ○ [Dealer Portal Roadmap](#dealer-portal-roadmap): Supplier directory for dealers

</details>

<details>
<summary><b>Monetization model</b> (5 core, 7 supporting)</summary>

- ● [Stripe Revenue Mirror & Payment Routing](#stripe-revenue-mirror--payment-routing): Revenue type and product on every payment
- ● [SpaceDownloadr](#spacedownloadr): \$5 single download or monthly passes
- ● [Segmented GTM Funnel](#segmented-gtm-funnel): Free, paid and subscription tiers by segment
- ● [Cell Pay Distribution Platform](#cell-pay-distribution-platform): Convenience fee, monthly fee and partner margin
- ● [Dealer Portal Roadmap](#dealer-portal-roadmap): Unit prices and monthly fees worked out per service
- ○ [HubSpot Revenue Data Model](#hubspot-revenue-data-model): Cost per lead and revenue per class roll up
- ○ [Free Class Engine](#free-class-engine): Each lifecycle path ends in the offer
- ○ [Member Lifecycle & Retention](#member-lifecycle--retention): Cancellation saves and failed-payment recovery protect revenue
- ○ [Incluzion Platform Map](#incluzion-platform-map): Paid and nonprofit posts, coupons and affiliate tracking
- ○ [Split Placement Network](#split-placement-network): Two recruiters split the placement fee
- ○ [Pay-by-Phone IVR](#pay-by-phone-ivr): Processing fee set per company, with promo codes
- ○ [Self-Service Payment Kiosk](#self-service-payment-kiosk): Processing-fee consent, plus phone and SIM sales

</details>

## Revenue systems for a financial education company

<sub>Current · Sept 2025 to present · Sr. Manager, Marketing Technology & Revenue Systems</sub>

Function head for marketing technology, reporting to the CEO. The business runs on weekly live free classes (Stocks & ETFs, REITs, Dividends, Retirement) that convert to toolkits, memberships, accelerators and summit tickets. I consolidated three CRMs into GoHighLevel, then built the HubSpot revenue platform from an empty portal in summer 2026, and wired payments, community, SMS, calling, AI agents and ad platforms into one data model. Most builds are published as step-by-step guides with code on GitHub, linked on each record. Scale is shown rounded; internal IDs, financials and names are left out.

### Domain 1 · Data model, revenue & attribution

#### HubSpot Revenue Data Model

*A custom object model that describes the business HubSpot's stock objects don't: classes, registrations, payments, subscriptions, ad spend, tickets and kits, joined by one session key.*

<sub>Source: HubSpot build-out report (audit log of 44K+ events, July to Sept 2026)</sub>

**Problem**

Revenue, ad spend and class attendance lived in Stripe, Meta, GoHighLevel and spreadsheets. Nobody could answer "what did this class cost, and what did it earn?" without a manual join.

**Design**

- Nine custom objects: Class Registration, Free Class Configuration, Stripe Payment and Subscription mirrors, Ad Spend Daily, Ticket and Prep Kit purchases, In-Person Event Registration and Shopify Customers, backed by 230+ custom properties.
- A single join key, `class_session` (date plus topic, for example `2026-08-19 - Stocks & ETFs`), is written by workflow onto registrations, payments and daily ad spend. Cost per lead and revenue per class roll up without a spreadsheet.
- Registration schema rebuilt off inherited GoHighLevel naming (19 legacy numbered fields archived) onto clean fields with first-touch and last-touch UTM pairs.
- Cross-platform IDs on the contact (GoHighLevel, SlickText, Mighty Networks) so every system can find the same person.
- Holds 700K+ contacts and 330K+ class registrations.

**Patterns:** Custom objects · Join-key design · Schema migration · First / last touch attribution

> "I picked one key every system could compute, class date plus topic, and made a workflow stamp it everywhere. That one field turned three disconnected datasets into a cost-per-class report."

![HubSpot Revenue Data Model diagram](diagrams/01-hubspot-revenue-data-model.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
erDiagram
  CONTACT ||--o{ CLASS_REGISTRATION : registers
  CONTACT ||--o{ PAYMENT_MIRROR : pays
  CONTACT ||--o{ SUBSCRIPTION_MIRROR : subscribes
  FREE_CLASS_CONFIG ||--o{ CLASS_REGISTRATION : "drives"
  CLASS_REGISTRATION }o--|| CLASS_SESSION : "class_session"
  PAYMENT_MIRROR }o--|| CLASS_SESSION : "class_session"
  AD_SPEND_DAILY }o--|| CLASS_SESSION : "class_session"
  CLASS_SESSION {
    string key "date + topic"
  }
```

</details>

#### Stripe Revenue Mirror & Payment Routing

*Every Stripe event, including the ones HubSpot's native sync never sees, lands in HubSpot as a payment record with a product name, then gets routed to the right fulfillment path.*

<sub>Source: build-out report · 4 public repos</sub>

**Problem**

HubSpot's Stripe sync copies live PaymentIntents only. Test payments, \$0 comp tickets and checkout sessions never arrived, payment records carried no product field, and nothing could be routed or reported by product.

**Design**

- Stripe webhooks post straight into HubSpot workflow triggers with no middleware. Payloads are trimmed to fit HubSpot's 50-property event limit, whose error message points at the wrong cause.
- Three data-model generations in two days. A charge-based object was dropped within a minute for payment intents; generation two was replaced the next day by mirrors with invoice and product fields, and the old objects and 17,911 records were torn down.
- The 80-property payment mirror adds what Stripe lacks: `revenue_type`, `product_category`, `class_session`, seven UTM fields and a CAPI-sent timestamp.
- A custom code action reads each Checkout Session's line items and writes product names onto the payment. A master router fans buyers out to ticket, accelerator, coaching, membership and upsell workflows.
- Test-mode payments mirror into the same object, flagged `Record Environment = Test` and keyed on a unique test key so retried events update instead of duplicating. Payment workflows can be tested without real charges.
- \$0 checkouts (comp tickets, 100%-off codes) create no PaymentIntent, so a dedicated branch fetches them from Stripe, writes them to the orders object, and a backfill script loads the history.
- Holds 80K+ payment records and 4K+ subscriptions with live status.

**Patterns:** Webhooks without middleware · Data mirroring · Router / fan-out · Idempotency keys · Test vs prod isolation · Backfill

> "I threw away two versions on purpose. Modeling on charges was wrong for subscriptions, and finding that out in one day was cheaper than reporting on the wrong grain for a year."

![Stripe Revenue Mirror & Payment Routing diagram](diagrams/02-stripe-revenue-mirror-and-payment-routing.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  ST[Stripe events<br/>live · test · $0 checkout] -- webhook --> HS[HubSpot workflow trigger]
  HS --> PM[(Payment mirror<br/>80 properties)]
  HS -- test mode --> TM[Same object<br/>env = Test · unique key]
  HS -- $0 session --> OR[(Orders object)]
  PM --> EN[Custom code: product names<br/>from checkout line items]
  EN --> R{Master payment router}
  R --> T1[Tickets]
  R --> T2[Accelerator]
  R --> T3[Coaching]
  R --> T4[Membership]
  R --> T5[Kits & upsells]
```

</details>

#### Conversion Attribution Pipeline

*Campaign source carried from the first ad click through a HubSpot order form and a Stripe Payment Link onto the payment record, then sent server-side to Meta and Google once per real sale or lead.*

<sub>Source: weekly reports · 4 public repos</sub>

**Problem**

30 to 50% of purchase revenue had no source. HubSpot form redirects dropped UTMs, Stripe silently drops UTM values it dislikes, and HubSpot's native conversion events could not send one deduplicated purchase per real payment. Ad platforms were optimizing on wrong signals.

**Design**

- A site header script stores UTMs and click IDs in a first-party cookie on landing, so they survive form redirects.
- A two-step HubSpot order form makes every buyer a contact first, then hands them to a Stripe Payment Link with email prefilled and the campaign attached.
- Payment Links redirect after payment, so Stripe copies UTMs onto the success URL. A workflow reads them back from the Checkout Session and writes them onto the payment record.
- Four custom code actions send Purchase and Lead to the Meta Conversions API and Google Ads: one event per settled payment at the amount actually charged, one per lead even on duplicate submits, with correct hashing. HubSpot's native integration was diagnosed against each failure and confirmed unsuitable by HubSpot support.
- Upstream fixes: ad-ID hidden fields, landing-URL capture persisted across multi-step funnels, pixel and CAPI audits that found duplicate events and a token with the wrong scope.
- Direct Graph API access gives Claude read access to ad accounts the Meta Ads MCP connector won't serve, without business-admin rights.

**Patterns:** Server-side conversions · Deduplication · First-party cookies · Meta CAPI · Google Ads API

> "Every failure in attribution is silent. A double count or a lost sale doesn't error; it just teaches the campaign the wrong thing. So every step in this pipeline ends in a check."

![Conversion Attribution Pipeline diagram](diagrams/03-conversion-attribution-pipeline.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart LR
  AD[Ad click<br/>UTMs + click IDs] --> CK[First-party cookie]
  CK --> F1[Order form step 1<br/>contact created]
  F1 --> PL[Stripe Payment Link<br/>email + campaign attached]
  PL --> SU[Success URL<br/>carries UTMs]
  SU --> WF[Workflow reads Checkout Session]
  WF --> PM[(Payment record<br/>amount + source)]
  PM --> M[Meta CAPI Purchase]
  PM --> G[Google Ads conversion]
```

</details>

### Domain 2 · Funnel engine & member lifecycle

#### Free Class Engine

*One configuration record drives a whole class launch, first in GoHighLevel custom values and then rebuilt as a HubSpot custom object: pages, calendar links, SMS schedules, redirects and tags across five subdomains and 100+ landing pages.*

<sub>Source: weekly reports, build-out report · 3 public repos</sub>

**Problem**

Every weekly class was launched by hand: titles, dates, YouTube links, SMS lists and tags set one by one across dozens of pages. Mistakes reached the public, and two classes could not run in the same week.

**Design**

- In GoHighLevel, every class detail lives in custom values; dual-class infrastructure gives each topic its own value and tag set so two classes can run at once.
- HubSpot has no account-wide custom values, so I built the equivalent: a configuration object with one record per class, read by seven custom page modules (date, countdown, replay window, video, calendar button) and by workflows through an "Active <Topic> Config" data source.
- A self-hosted Add to Calendar bridge replaced a paid service: one page reads the event from custom values, converts Eastern time to UTC, and returns a Google link or an .ics file. Fixed daylight-saving, HTML-in-values and merge-tag crashes across five versions.
- An SMS scheduler turns one class date into nine SlickText campaigns, converting each Eastern send time to UTC correctly across daylight saving. A list-sync step finds or creates each registrant in SlickText first.
- A numbered lifecycle: registration record, attribution events, nurture, attended (from the watch-now page) or watched replay, each with its own nurture, then the offer.
- Permanent restream redirects update when the class flips, so nobody rushes a new YouTube link at the end of a live class.

**Patterns:** Configuration-driven design · Lifecycle state machine · Time-zone correctness · Platform parity · Vendor replacement

> "I moved the launch from a checklist to a record. Change one configuration object and every page, calendar link, SMS campaign and tag for that class follows."

![Free Class Engine diagram](diagrams/04-free-class-engine.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart LR
  CFG[(Class configuration<br/>GHL custom values → HubSpot object)] --> PG[Pages · countdown · replay]
  CFG --> CAL[Add to Calendar bridge]
  CFG --> SMS[9 SlickText campaigns<br/>ET → UTC]
  CFG --> RD[Redirects + restream link]
  PG --> R1[Registration record]
  R1 --> A{Attended?}
  A -- Watch now --> R4[Attended nurture]
  A -- Replay --> R5[Replay nurture]
  R4 --> OF[Offer]
  R5 --> OF
```

</details>

#### Member Lifecycle & Retention

*Membership events from Mighty Networks and Stripe drive onboarding, engagement scoring, cancellation saves and failed-payment recovery, all from one router.*

<sub>Source: weekly reports · 5 public repos</sub>

**Problem**

Members bought in Mighty Networks and paid in Stripe, but the CRM did not know who joined, who stalled, who cancelled or whose card failed. Churn was invisible until it happened.

**Design**

- A webhook router receives every Mighty Networks event at one URL and routes on `event_type`: purchases (skip \$0, tag annual or monthly, start onboarding, tag renewal month), cancellations, joins, purchase requests and course progress.
- Cancellation save: the webhook fires on the cancel click, not when access ends, so the router holds the contact until 7 days before access ends, then sends a downsell sequence.
- Failed-payment recovery replaced a paid dunning tool: `charge.failed` records the decline reason, `invoice.payment_failed` sends a sequence chosen by that reason with the member's own invoice link. Initial emails reached about 50% opens.
- Engagement: a daily Apps Script copies each member's last-visited date (Host-token Headless API only) and pushes only changed dates. It feeds a hot / warm / cold / dormant / frozen score. A bulk-paste bug was fixed with an hourly diff-hashed sync.
- Course progress: one custom-object record per member per course, created once then updated, after mapping the request shape GoHighLevel's API accepts instead of a bare 422.
- Onboarding activation: an SMS check-in asks which of five milestones a member finished, tags progress 0 to 100%, sends one next step, and nudges through a Conversation AI bot. Built and tested; not yet launched to live members.

**Patterns:** Event router · Churn prevention · Dunning · Diff-based sync · Engagement scoring

> "The cancel webhook fires the moment someone clicks cancel, weeks before they lose access. Holding them until a week before the end date turned a lost member into a save window."

![Member Lifecycle & Retention diagram](diagrams/05-member-lifecycle-and-retention.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  MN[Mighty Networks webhook] --> R{Router on event_type}
  R -- purchased --> P[Tag plan · start onboarding]
  R -- canceled --> C[Hold until 7 days<br/>before access ends] --> DS[Downsell sequence]
  R -- course progress --> CO[(Progress record<br/>per member per course)]
  R -- joined --> J[Create contact]
  ST[Stripe] -- charge.failed --> FR[Record decline reason]
  ST -- invoice.payment_failed --> FS[Sequence by reason<br/>+ invoice link]
  LV[Daily last-visited sync] --> SC[Hot · warm · cold · dormant · frozen]
  P --> OB[Activation check-in bot]
```

</details>

### Domain 3 · Conversations, sales routing & AI agents

#### Sales Routing & Conversations

*Calls, texts, community DMs and bookings routed to the right rep and logged on the contact, including an AI voice and SMS agent that books straight into HubSpot.*

<sub>Source: weekly reports · 3 public repos</sub>

**Problem**

Inbound calls went unhandled, every marketing blast flooded reps' inboxes with STOP and thumbs-up replies, members' Mighty Networks DMs lived outside the CRM, and high-ticket enrollment calls had no-shows.

**Design**

- Aloware AI agent booking: the agent books by SMS or voice onto a rep's real calendar through HubSpot's round-robin meeting link. No scheduler, no middleware. Every setup step ends in a check because the failure mode is HTTP 200 with nothing booked.
- Filtered inboxes (designed, not yet built): an AI agent sorts replies to marketing texts and moves only buyers to a toll-free sales line and their owner with one automatic text, because Aloware cannot move a conversation between lines.
- Two-way Mighty Networks DM sync in Apps Script: member DMs become notes on the HubSpot contact every 15 minutes; a rep's reply typed in HubSpot goes out as a DM every 5. It refuses to write until an ID check and inbox baseline pass.
- GoHighLevel phone tree (enrollment, members, support), role-scoped inboxes (each rep sees only their contacts; collections sees only failed payments), auto-assigned conversations and a round-robin calendar.
- Enrollment call protection: after booking, leads are classified engaged, silent or at-risk, message cadence adjusts, and at-risk appointments go to a review queue.

**Patterns:** AI agent tooling · Two-way sync · Round robin · Role-based access · Aloware · HubSpot · GHL

> "Most failures in this stack are silent: a 200 response with nothing booked. I design every integration so the last step is a check a non-engineer can run."

![Sales Routing & Conversations diagram](diagrams/06-sales-routing-and-conversations.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart LR
  C[Contact SMS or call] --> AI[Aloware AI agent]
  AI -- book --> RR[HubSpot round-robin<br/>meeting link]
  RR --> REP[Rep calendar + meeting on contact]
  MB[Marketing text reply] --> SORT{AI sorts reply}
  SORT -- buyer --> SL[Toll-free sales line<br/>+ owner]
  SORT -- noise --> X[Stays in marketing]
  MDM[Mighty Networks DM] <-- 15 / 5 min --> HN[HubSpot contact notes<br/>+ reply property]
```

</details>

#### Conversational AI & Knowledge Pipeline

*A customer-facing AI agent on SMS, social and the member community, fed by a transcription pipeline that turns calls, live classes and meetings into its knowledge base, plus Claude connected to the CRM and ad accounts for operations.*

<sub>Source: weekly reports · 4 public repos</sub>

**Problem**

Support, sales and member questions arrived around the clock across SMS, Facebook, Instagram and the community. The answers already existed, but only inside thousands of call recordings, class videos and podcast episodes.

**Design**

- A GoHighLevel Conversation AI agent replaced ManyChat on social, runs as a help-desk bot embedded in Mighty Networks, and answers on the replay page.
- Human-in-the-loop controls: a thumbs-down training loop run by support, a stop-bot tag, 10 minutes of silence after a rep sends a manual message, and no call booking offered to non-customers.
- Knowledge pipeline: thousands of call recordings bulk-transcribed through a declare, upload, poll, download API pattern, cleaned into readable transcripts, and packed into CSVs under the knowledge base's 50 MB limit.
- Long recordings: a Gemini pipeline splits 7+ hour meetings into 45-minute chunks, uses a voice sample per speaker for labels, shifts timestamps back to the meeting clock, and resumes across free-tier quota days.
- Live class questions: the YouTube chat replay is exported and filtered to audience questions for FAQs and follow-up.
- Operations: Claude connected to GoHighLevel and HubSpot through MCP with read-only scopes, and to Meta ad accounts through the Graph API. Weekly reporting is assembled by Claude from seven sources (Slack, calendar, email, Asana, CRM audit logs and AI chat exports).

**Patterns:** LLM agents · Human in the loop · Transcription pipelines · MCP · Python · Gemini · Claude

> "The bot is only as good as what it has read. Most of the work was the pipeline that turned years of calls and classes into something it could read."

![Conversational AI & Knowledge Pipeline diagram](diagrams/07-conversational-ai-and-knowledge-pipeline.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart LR
  REC[Call recordings] --> TR[Bulk transcription]
  MTG[7+ hr meetings] --> GM[Gemini chunks<br/>+ speaker labels]
  YT[YouTube Live chat] --> Q[Question export]
  TR --> KB[(Knowledge base<br/>CSV under 50 MB)]
  GM --> KB
  Q --> KB
  KB --> BOT[Conversation AI agent<br/>SMS · social · community]
  BOT -- thumbs down --> TRN[Support retrains]
  REP[Rep sends message] -. pause bot .-> BOT
```

</details>

### Domain 4 · Platform operations & migration

#### Email Infrastructure Re-architecture

*Bulk sending to a half-million-contact list moved onto a dedicated provider and rebuilt on correct DNS, authentication and suppression, after four platform blocks in six weeks.*

<sub>Source: weekly reports, May to July 2026</sub>

**Problem**

The CRM's built-in sender kept pausing at volume, was the largest line on the CRM bill, and the vendor's support said DNS was clean when it wasn't.

**Design & incident response**

- Moved sending onto Mailgun (about 95% lower sending cost) with a new warmed sending subdomain, and rebuilt the delivery-tracking webhooks into the CRM.
- An independent DNS audit found the dedicated IP's reverse DNS had pointed to an unrelated domain for about five months. Fixed SPF, A and PTR records and filed the dispute in writing.
- A second, separate fault: the delivery webhook was broken, so 56,898 delivered emails showed as about 46 in the CRM. Delivery logs showed 97 to 99% actual delivery.
- Remediation on the next suspension: 2048-bit DKIM, a DMARC path from none to quarantine, suppression of hard bounces and 90-day non-openers, restart on engaged segments, and Mailgun kept as failover.
- Standing rules: test with mail-tester before any blast over 1,000 contacts, subscription categories so opt-outs still receive transactional mail, sends scheduled hours early to fit throughput limits, and marketing on its own subdomain to protect corporate reputation.

**Patterns:** Deliverability · SPF · DKIM · DMARC · PTR · Failover · Root-cause analysis · Mailgun

> "There were two unrelated faults at once: a bad PTR record and a broken tracking webhook. The second made the first look much worse than it was. I trust delivery logs over dashboards."

![Email Infrastructure Re-architecture diagram](diagrams/08-email-infrastructure-re-architecture.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  CRM[CRM campaigns] --> MG[Mailgun<br/>dedicated subdomain]
  MG --> DNS{DNS + auth<br/>SPF · DKIM 2048 · DMARC · PTR}
  DNS --> INBOX[Inbox providers]
  MG -- delivery webhooks --> CRM
  SUP[Suppression<br/>hard bounces · 90-day non-openers] --> CRM
  MT[mail-tester gate<br/>before 1,000+ sends] --> CRM
  MG -. failover .- ALT[Backup sender]
```

</details>

#### CRM Consolidation & Platform Migration

*Three contact databases merged into one GoHighLevel account, legacy tools retired, then a hybrid move to HubSpot as the revenue system of record.*

<sub>Source: weekly reports, Jan to July 2026 · 1 public repo</sub>

**Problem**

Contacts were split across ActiveCampaign and two GoHighLevel accounts with heavy overlap. The legacy email platform alone cost many times more than the CRM, and no tool gave a full view of a customer.

**Design**

- Deduplicated three lists to 520K+ unique contacts and migrated them into one GoHighLevel account, mapping tags case by case.
- Retired ActiveCampaign. Its API has no bulk delete and the rate limit made a 600K-contact wipe a 200-hour job, so I wrote a resumable script and finished with a server-side wipe through support.
- Moved the funnel and website off ClickFunnels, WordPress hosting and a paid page host onto the CRM, and moved the site to path-based URLs instead of new subdomains.
- Evaluated a BigQuery and Looker warehouse. The connector timed out on 530K contacts with no incremental loading, so I wrote a post-mortem and moved reporting to CRM dashboards and AI-assisted reports.
- Ran a GoHighLevel vs HubSpot gap analysis and chose a hybrid: HubSpot as the revenue system of record, SlickText kept for SMS, Aloware for telephony. The migration plan grew to a 76-page build document.
- Tech-stack and vendor-fee audits found an automation plan on the wrong tier, payment-processing fees to renegotiate and community-platform overages.

**Patterns:** Data migration · Deduplication · Build vs buy · Cost optimization · Post-mortems

> "Knowing when to stop scripting is part of the job. The delete script worked, but at one call per second a support ticket was the faster architecture."

![CRM Consolidation & Platform Migration diagram](diagrams/09-crm-consolidation-and-platform-migration.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart LR
  AC[(ActiveCampaign)] --> DD{Dedupe<br/>520K+ unique}
  G1[(GHL account A)] --> DD
  G2[(GHL account B)] --> DD
  DD --> GHL[(One GHL account)]
  GHL -- contact sync webhook --> HS[(HubSpot<br/>revenue system of record)]
  AC -. retired .-> X[Wiped]
  CF[ClickFunnels · WordPress] -. moved .-> GHL
```

</details>

### Independent build · Sept 2026

#### Salesforce Referral-to-Delivery

*A Salesforce Developer Org build for a consulting firm: partner referral intake through qualified lead, conversion, a guided sales Path, and an automatic project on Closed Won.*

<sub>Source: solutions architect assignment, video walkthrough · 1 public repo</sub>

**Design**

- Branded Web-to-Lead referral form that captures the referred business and the referring partner and tags the lead as a referral.
- Lead converts to Account, Contact and Opportunity; prospects, clients, referral partners and competitors are Account record types.
- Custom sales process with a guided Path. A record-triggered Flow creates a Project when a deal closes and promotes the account from Prospect to Client.
- Kept deliberately simple: standard objects first, one custom object, one automation. Delivered with a click-by-click build plan, QA and verification doc, and a timed training script.

**Patterns:** Salesforce · Web-to-Lead · Record types · Flow · Path

![Salesforce Referral-to-Delivery diagram](diagrams/10-salesforce-referral-to-delivery.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart LR
  F[Partner referral form] --> L[Lead · referral]
  L --> Q{Qualified?}
  Q -- convert --> A[Account · Contact · Opportunity]
  A --> P[Guided sales Path]
  P -- Closed Won --> FL[Flow]
  FL --> PR[Project created]
  FL --> CL[Account → Client]
```

</details>

## Incluzion (Spendwith Corp) and client systems

<sub>2019 to 2022 · CEO / Founder, then CTO</sub>

A remote-work platform for Black and Latinx professionals with four products on one community: a remote jobs board, a services marketplace, a learning platform and the community itself. By March 2021 it had 3,000+ professionals, 300+ remote jobs posted and \$63K in 2020 revenue, sold as job posts (\$199+), job wrapping and hosted job sites (\$100+/mo) and retained search (20%). Most diagrams below are clean redraws of the original Lucid files, linked on each record; the six 2021 to 2022 n8n systems are drawn from screen recordings, exports and forum posts.

### Domain 1 · Data integration

#### ATS Translator API

*A normalization layer that takes job data from seven applicant tracking systems and maps it into one canonical job-form schema.*

<sub>Source: Lucid · "Incluzion Translator API" · [Open original](https://lucid.app/lucidchart/ee267e83-670a-4334-b847-21bc3ce6dc42/edit)</sub>

**Problem**

Every ATS exposes jobs in a different shape. Greenhouse nests location under `offices[].name` and `location.name`; Lever uses `text`, `description` and `lists`. A job board that accepts all of them cannot hard-code each one into the posting form.

**Design**

- One adapter per source (Greenhouse, Lever, Workable, Recruitee, RecruiterBox, SmartRecruiters, JazzHR / Applytojob).
- A single translator maps source fields to a canonical model: `location → title → content → companyname`.
- The job form consumes only the canonical model, so adding an eighth ATS touches one adapter and nothing downstream.
- Shipped: a February 2022 screen recording of the live Post a Job page shows single-job import buttons for the same seven systems.

**Patterns:** Adapter pattern · Canonical data model · REST · JSON mapping

> "I decoupled sources from the consumer with a canonical schema, which is the same move you make in an iPaaS or a CDP when you onboard a new connector."

![ATS Translator API diagram](diagrams/11-ats-translator-api.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart LR
  GH[Greenhouse] --> T
  LV[Lever] --> T
  WK[Workable] --> T
  RC[Recruitee] --> T
  RB[RecruiterBox] --> T
  SR[SmartRecruiters] --> T
  JZ[JazzHR / Applytojob] --> T
  T{{Translator<br/>field mapping}} --> C[(Canonical job<br/>location · title<br/>content · company)]
  C --> F[Job posting form]
```

</details>

#### Job Import Pipeline

*Ingestion design for pulling portfolio-company jobs from VC firms into a WordPress job board, with dedupe rules, source tagging and white-label output.*

<sub>Source: Lucid · "WP Jobs Manager Flow" (4 regions, includes ERD entities) · [Open original](https://lucid.app/lucidchart/7492a216-52f3-471e-9d0f-52714abd4c88/edit)</sub>

**Problem**

VC funds publish portfolio jobs two ways: through Getro-hosted boards (Backstage Capital) or their own sites (Magma Partners). Jobs must attach to the right company profile, never duplicate on re-import, and stay filterable by origin.

**Design**

- Two ingestion paths: a Getro integration for hosted boards, a JobSpikr scraper integration for everything else.
- Match key is company name plus Getro company ID. If the company exists, jobs attach to it; if not, the pipeline creates the profile first, then imports.
- Each job carries a relational record: owning user (the fund), company profile, and an `imported` flag (`y` or `y-getro`).
- A filter entity separates `Imported`, `Getro` and `User Submitted` jobs on the board.
- The same data feeds a white-label board per customer at `company.incluzion.co`.

**Patterns:** ETL · Idempotent upsert · Entity resolution · Data lineage tags · Multi-tenant

> "The parent record has to exist before the child imports, and the match key prevents duplicates on every re-run. That is the same ordering problem as loading Accounts before Contacts and Opportunities in a CRM migration."

![Job Import Pipeline diagram](diagrams/12-job-import-pipeline.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  A[VC portfolio jobs] --> B{Hosted by Getro?}
  B -- Yes --> G[Getro integration]
  B -- No --> J[JobSpikr integration]
  G --> M{Company exists?<br/>name + Getro ID}
  J --> M
  M -- Yes --> X[Attach jobs to<br/>existing profile]
  M -- No --> N[Create company profile<br/>assign to fund user] --> X
  X --> D[(Job record<br/>user · company · imported flag)]
  D --> B1[Incluzion job board<br/>filters: Imported · Getro · User]
  D --> B2[White-label board<br/>company.incluzion.co]
```

</details>

**Shipped: from the 2021 sales deck**

<table>
<tr><td align="center" valign="top"><a href="pc/incluzion-amplification.jpg"><img src="pc/incluzion-amplification.jpg" alt="Aggregation and amplification slide: portfolio companies flow into Incluzion and out to DEI channels" width="180"></a><br><sub>Aggregation &amp; amplification</sub></td><td align="center" valign="top"><a href="pc/incluzion-three-steps.jpg"><img src="pc/incluzion-three-steps.jpg" alt="Three-step slide: define network, auto-sync daily, amplify" width="180"></a><br><sub>Define, sync daily, amplify</sub></td></tr>
</table>

#### Getro Job Import Workflow

*An n8n test build of the job import: it reads a list of hosted job boards, breaks each into single jobs, filters and classifies them, and posts them to the staging job board.*

<sub>Source: n8n screen recording (Dec 31, 2021), the workflow's board list and log sheets (Dec 2021 to Jan 2022), developer chat (Dec 2021 to Jan 2022); diagram redrawn from the recording · Built the n8n workflow; a contract developer wrote the site's import endpoint</sub>

**Problem**

The import design needed to run across many Getro-hosted boards. Each board holds many jobs, only some of them belong on a remote-jobs site, and running the import again can't create the same job twice.

**Design**

- **Two loops:** an outer loop takes one board at a time and an inner loop takes one job at a time. An "items left" check decides whether to take the next job or the next board.
- **Pacing:** wait steps sit after the fetch and after the parse, so boards aren't requested back to back.
- **Filter before paid calls:** jobs pass two checks before the text classifier sees them.
- **Classify:** Google Cloud Natural Language labels the job text.
- **Load:** an HTTP POST sends the job to the staging site's import endpoint.
- **Duplicates:** the endpoint answers "already exists" for a job it holds, so the target decides, not the workflow.
- **Log:** title, apply link, the endpoint's response and the request go to a sheet, so each job can be traced.

**What the data showed**

| Measure | Value |
| --- | --- |
| Board entries loaded for the recorded run | 258 |
| Entries started when the recording ended | 23 |
| Single jobs parsed from them | 1,672 |
| Jobs that passed the filters | 111 (6.6%) |
| Of those: classified, sent to the endpoint and logged | 111 of 111 |
| Rows in the surviving log sheet | 3,124, covering 1,487 distinct links |
| Log rows answered "already exists" | 1,128 |
| Log rows with no response | 1,996 |
| Jobs processed across 31 Getro boards, by Dec 30, 2021 (developer chat) | about 14,000 |
| Jobs posted to the board and tweeted in one morning, Jan 7, 2022 (developer chat) | 300+ |

Filtering first meant 111 classifier calls instead of 1,672.

**What I'd change**

- Log rejected jobs with the reason, so the 93% that dropped out can be checked.
- Save a checkpoint per board, so a stopped run continues from where it ended.
- Make a blank response an error. 1,996 log rows have none, so the sheet alone can't show whether those jobs were created.
- Use a database and a queue instead of a sheet and nested loops.

**Patterns:** Batch ETL · Nested loops · Filter before paid calls · Target-side dedupe · Request logging · Staging first

> "I put the cheap checks in front of the classifier. Out of 1,672 jobs, 111 reached it, and each one was sent to the import endpoint and logged."

![Getro job import diagram](diagrams/27-getro-job-import.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  I[List of job boards] --> O[Outer loop<br/>one board at a time]
  O --> F[Fetch data, then wait]
  F --> P[Parse into single jobs, then wait]
  P --> N[Inner loop<br/>one job at a time]
  N --> K{Passes filters?}
  K -- Yes --> G[Google Cloud Natural Language<br/>classify text]
  G --> H[POST to staging job import endpoint]
  H --> L[Log title, link and response] --> N
  K -- No --> E{Jobs left in this board?}
  E -- Yes --> N
  E -- No --> O
```

</details>

#### Remote-Jobs Signal Pipeline

*Keyword searches on Twitter, filtered by a trained text classifier, so hiring managers' posts become CRM contacts and noise doesn't.*

<sub>Source: n8n and Zapier screen recordings (Sept to Dec 2021), an exported n8n workflow (Oct 2021), a workflow list (Nov 2021), Amazon Comprehend batch output and AWS usage export (Nov 2021); diagram redrawn from the recordings · Built the workflows and trained the classifier; custom MonkeyLearn and Nimble n8n nodes written by developers</sub>

**Problem**

Hiring managers announce remote openings in tweets. A search for "hiring" and "remote" also returns job seekers, spam and on-site roles ("not accepting remote candidates" matches too). Keywords alone couldn't decide which authors belonged in the CRM.

**Design**

- **Version 1, Zapier:** Twitter search, Google Sheets lookup, a filter, MonkeyLearn classification, then a Nimble contact.
- **Version 2, self-hosted n8n on AWS Lightsail:** one workflow per search phrase (numbered up to 14), with PostgreSQL as the n8n database.
- Each scheduled run searches Twitter, reshapes the result and handles one tweet at a time. Batching one by one was a fix: sending all new tweets through together made the CRM lookup return several matches and broke the steps after it.
- The cheap checks come first. A sheet lookup and a Nimble lookup drop tweets and authors already handled, so the classifier sees only new ones.
- An exported draft from October 2021 remembers the tweet IDs of the last run so repeats stop there, then drops accounts whose handle or name marks them as job bots or boards.
- Wait steps and branches space out API calls.
- **Classifier, round 1 (MonkeyLearn):** a two-label model, `remote_tweet` and `not_remote_tweet`.
- **Classifier, round 2 (Amazon Comprehend):** a custom classifier trained on tagged tweets, tested as a batch job and behind real-time endpoints, then switched off because always-on endpoints cost too much for this volume.
- On the shared instance, a guard workflow checks for running or waiting executions before starting, so runs don't overlap.

**What the data showed**

| Measure | Value |
| --- | --- |
| Batch predictions reviewed | 22,043 |
| Predicted `remote_tweet` / `not_remote_tweet` | 13,599 / 3,566 |
| Predicted a third label, `Link`, that the two-label design didn't include | 4,878 (22%) |
| Verified training file that followed | 9,609 rows, two labels only |
| Comprehend training time billed, Nov 2 to 6, 2021 | about 10.3 hours |
| Real-time endpoints billed, Nov 2 to 11, 2021 | about 577 endpoint-hours |
| n8n runs, whole instance, Dec 12, 2021 to Mar 24, 2022 | about 293,000, from execution IDs |

The `Link` label is the useful finding. 95% of top scores were 0.9 or higher, so confidence alone hides it; a count by label in a later review of the saved output shows it.

**What I'd change**

- The verified training file still has 1,596 duplicate rows, and 86% of rows carry one label. Remove duplicates and balance the classes before training.
- Keep a labelled test set. The files I have show predictions and confidence, not accuracy.
- Start with scheduled batch jobs. Real-time endpoints bill by time whether or not tweets arrive, which is the cost that ended the Comprehend test.
- Replace the sheet lookup with a database key on tweet ID.

**Patterns:** Stream filtering · Dedupe before paid calls · Text classification · Training-data quality · Overlap guard · No-code to self-hosted migration · Cost-driven design

> "The model looked confident. When I went back through the saved output, 22% of predictions carried a label that wasn't in the design. Now I check label counts before I trust scores."

![Remote-Jobs Signal Pipeline diagram](diagrams/24-remote-jobs-signal-pipeline.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  C[Schedule: one workflow per search phrase] --> T[Twitter search]
  T --> F[Reshape fields] --> B[One tweet at a time]
  B --> S{Already in the sheet?}
  S -- Yes --> B
  S -- No --> N{Author already in Nimble?}
  N -- Yes --> B
  N -- No --> K[Text classifier<br/>MonkeyLearn, then Amazon Comprehend]
  K --> R{remote_tweet?}
  R -- No --> B
  R -- Yes --> W[Log to sheet, add Nimble contact] --> B
  W -. tagged tweets .-> Q[Training data] -. retrain .-> K
```

</details>

### Domain 2 · Platform architecture

#### Incluzion Platform Map

*End-to-end system map for Spendwith Corp (dba Incluzion): sourcing, CRM, job board, community, learning platform, support and growth tooling, with the people who operate each part.*

<sub>Source: Lucid · "Incluzion flow" (80+ nodes, sequenced API calls) · [Open original](https://lucid.app/lucidchart/74613a5b-d6c3-4093-ad98-e0638f582c69/edit)</sub>

**Problem**

Hiring managers post openings on LinkedIn and Twitter, not on job boards. The platform needed to capture those posts, turn them into free job listings automatically, and use that as the first touch in a sales motion.

**Design**

- A Chrome extension scrapes the post (name, handle, post URL, job link) and POSTs it to Nimble CRM.
- The extension reads back the contact ID, then calls the Incluzion Job Post API with `contactID` and `job_url`.
- The importer plugin creates a complimentary listing, then writes the public job URL back to the Nimble contact.
- LinkedIn and Twitter posting bots pull the URL from Nimble and reply to the original post with a call to action.
- A tracking dashboard logs contact ID, job URL, preview URL or error code, and update status for every import.
- Around the core: paid and nonprofit job posts with coupon codes, freelance RFPs with hours tracking (Tmetric), affiliate tracking (FirstPromoter), Mailchimp newsletter, Tawk.to support, Slack/BuddyBoss community, and a course platform.

**Patterns:** Closed-loop CRM write-back · Browser extension · REST · Observability log · Product-led growth

> "I designed the record to round-trip: the CRM contact gets the job URL back, so outreach and attribution run off one ID. I was CTO on this one."

![Incluzion Platform Map diagram](diagrams/13-incluzion-platform-map.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
sequenceDiagram
  participant S as Social post
  participant X as Chrome extension
  participant N as Nimble CRM
  participant API as Job Post API
  participant P as Importer plugin
  participant B as Posting bot
  S->>X: Hiring post identified
  X->>N: POST name, handle, post URL, job link
  N-->>X: contactID
  X->>API: POST contactID + job_url
  API->>P: Create complimentary listing
  P->>N: Write public job URL to contact
  B->>N: GET job URL
  B->>S: Reply with CTA + listing link
  P-->>P: Log status to tracking dashboard
```

</details>

#### Self-Hosted n8n Platform

*The AWS server and operating rules under the Incluzion automations: one self-hosted n8n instance that ran the jobs, Spaces, SpaceDownloadr and job import workflows.*

<sub>Source: n8n community threads (Sept 2021 to Apr 2022), n8n screen recordings and execution IDs (Dec 2021 to Mar 2022); diagram drawn from them · Set up and ran the Lightsail server and built the workflows</sub>

**Problem**

The first flows ran in Zapier. Moving to self-hosted n8n gave full control of loops, custom code and custom nodes, but the server, its databases, timeouts, rate limits and overlapping runs became our problem to solve.

**Design**

- **Server:** n8n installed with npm on an AWS Lightsail instance, behind its own subdomain, with PostgreSQL as the n8n database. The plan in October 2021 was 2 GB of memory and 1 vCPU.
- **Application data:** a separate AWS Lightsail database holds what the workflows look up, such as followed accounts and processed items.
- **Chaining:** large jobs are split into numbered workflows that start each other by webhook instead of one long run.
- **Overlap guard:** a first workflow reads n8n's own executions and checks for running and waiting runs before work starts.
- **Rate limits:** two sets of credentials, a check for too-many-requests responses, and wait steps.
- **Failure handling:** retry on fail on database steps, after a longer timeout alone didn't fix them.

**What the data showed**

| Measure | Value |
| --- | --- |
| Runs, whole instance, Dec 12, 2021 to Mar 24, 2022 | about 293,000, from execution IDs |
| Average over those 102 days | about 2,900 a day |
| n8n versions seen over the period | 0.151 to 0.169 |

**What broke**

- A workflow ran twice at once, although its schedule was 18 minutes apart. The overlap guard followed within days.
- The guard missed runs in wait status. The endpoint was wrong and its filters weren't applied; a corrected endpoint and a version update fixed it.
- The guard first let a run start while two others were running; comparing workflow IDs as text fixed the match.
- Long runs stopped with a timeout message, and the workflow timeout setting was the suspect.
- MySQL steps began failing with connection timeouts in April 2022. Raising the timeout changed the error; retry on fail appeared to clear it.

**What I'd change**

- Run n8n in queue mode with workers, and set a concurrency limit per workflow instead of a hand-built guard.
- Keep exported workflows in version control, so the system can be rebuilt after the server is gone.
- Add alarms on failed runs, memory and database connections.
- Keep credentials in a secrets store and rotate them.

**Patterns:** Self-hosted automation · AWS Lightsail · Concurrency control · Retry and timeout handling · Rate-limit handling · Separate system and application databases

> "Running it ourselves meant the failures were ours too. Two runs at once, rate limits, database timeouts: each one became a rule on the platform instead of a fix in one workflow."

![Self-hosted n8n platform diagram](diagrams/28-self-hosted-n8n-platform.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  S[Schedules and webhooks] --> G{Same work already<br/>running or waiting?}
  G -- Yes --> X[Stop, wait for next schedule]
  G -- No --> N[Self-hosted n8n<br/>on AWS Lightsail]
  N <--> P[(PostgreSQL<br/>n8n database)]
  N <--> M[(MySQL on Lightsail<br/>application data)]
  N --> A[API and database steps]
  A --> R{Too many requests<br/>or timeout?}
  R -- Too many requests --> B[Second credentials or wait] --> A
  R -- Timeout --> T[Retry on fail] --> A
  R -- No --> O[Posts, contacts, jobs, files]
```

</details>

#### Twitter Spaces Discovery Bot

*A chain of n8n workflows that found live and scheduled Twitter Spaces for an audience, kept the ones hosted by accounts it followed, screened the titles and posted them.*

<sub>Source: n8n screen recordings (Dec 2021 to Jan 2022), an exported sample workflow and workflow list (Dec 2021) and n8n community threads; diagram redrawn from the recordings · Created the account and built the n8n workflows; a developer wrote the term-check function and helped with the nested loops</sub>

**Problem**

Twitter Spaces were live audio rooms that were easy to miss. The Black Spaces account was set up to find relevant rooms and share them without someone searching all day. Search alone returned too much, so the account needed a rule for which rooms to trust and a screen for offensive titles.

**Design**

- **Numbered workflows:** search terms were split across eight numbered workflows that ran in order, each started by webhook.
- **Overlap guard:** the first workflow reads n8n's executions list and checks for running and waiting runs before a new pass starts.
- **Trust rule:** a Space qualifies if its host or a co-host is an account the bot follows.
- **Co-host check:** Twitter's lookup showed whether someone was the host but not a co-host, so the workflow splits out each co-host ID and looks it up in a MySQL table of followed accounts.
- **Rate limits:** the lookup step checks for Twitter's too-many-requests response and has a second set of credentials to continue with.
- **Title screen:** titles are checked against a list of derogatory terms, held in Google Sheets first and then MySQL.
- **Language step:** the career version also sends text to Google Cloud Natural Language.
- **Post:** the account posts the Space with its title and the start time in Eastern and UTC.
- **Second audience:** a separate career workflow used the same checks for job-related Spaces.

**What broke**

- A loop over co-hosts inside a loop over Spaces dropped data: with two co-hosts, the second ID came through empty or repeated. The pattern was rebuilt in a small test workflow to isolate it.
- The term check matched parts of words. It flagged "How to Break into Google AMA" because a listed term appears inside "How".
- The same filter was copied into several workflows, so one fix had to be repeated in each.
- A reconnected merge node crashed a run in December 2021.

**What I'd change**

- Match whole words, and log the title and matched term for review.
- Put the filter and co-host check in one shared sub-workflow.
- Replace the nested loops with one SQL query that takes the host and all co-host IDs together.
- Use one queue with a concurrency limit instead of checking the executions list.

**Patterns:** Scheduled discovery · Allow-list trust rule · Nested loop handling · Rate-limit handling · Overlap guard · Content screening

> "Twitter could tell me if someone was the host, but not a co-host. I kept the accounts we followed in MySQL and checked each co-host ID there, so a Space still counted when a trusted person was co-hosting."

![Twitter Spaces discovery diagram](diagrams/26-twitter-spaces-discovery.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  T[Trigger: Clean Up workflow] --> G{Executions running<br/>or waiting?}
  G -- Yes --> X[Stop]
  G -- No --> S[Numbered search workflows<br/>chained by webhook]
  S --> L[Twitter Spaces lookup<br/>second credential set if rate limited]
  L --> C[Split out co-host IDs]
  C --> M[(MySQL: followed accounts)]
  M --> Q{Host or any<br/>co-host followed?}
  Q -- No --> X2[Skip]
  Q -- Yes --> F{Title passes<br/>term filter?}
  F -- No --> X2
  F -- Yes --> P[Post with title<br/>and start time]
```

</details>

#### SpaceDownloadr

*A Twitter bot and paid website that turned a recorded Twitter Space into an MP3 for its host, with a host-only rule, a preview and download passes.*

<sub>Source: n8n and product screen recordings (Feb to Apr 2022), pricing sheet (Mar 2022); diagram redrawn from the recordings · Created the product and built the n8n workflows, with developer help on the site and downloader</sub>

**Problem**

Hosts wanted their Space audio for podcasts and YouTube. Twitter kept recordings for 30 days, and its own route was to request a data archive and convert a TS file. Hosts needed the audio without that work, and nobody else should be able to take it.

**Design**

- **Two ways in:** tag the bot on a tweet that contains the Space, or paste the Space link on the website.
- **Permission rule:** through the bot, only the host or a co-host can request the file, and they must follow the bot.
- **Filter before work:** the workflow checks that the tweet mentions the bot, wasn't already answered and contains a Space, then checks MySQL for an existing Space ID.
- **Rate limits:** each Twitter lookup is followed by a too-many-requests check, with a second lookup path when the first is limited.
- **Quoted tweets:** when the mention quotes another tweet, the workflow looks up the original to find the Space link.
- **Download step:** n8n calls a downloader endpoint on the website, which returns a success flag and the MP3 link. A Space is a playlist of small audio chunks; one test had 1,103.
- **Delivery:** the first version replied with the link. Later the bot sent it by direct message, to a page that plays 20% of the audio as a preview.
- **Payment:** \$5 for one file, or monthly passes of 5, 10, 25 or 50 downloads (\$20, \$35, \$70 and \$100), using Easy Digital Downloads and PayPal on WordPress.
- **Returning hosts:** Twitter sign-in opens a dashboard that lists their Spaces and past downloads.

**What broke**

- In testing, the first call to the downloader returned nothing and the second worked, so a request that waits for the file is fragile.
- Some hosts' tweets never appeared in Twitter search, so the bot couldn't see their mentions. A backup method covered that.
- The same tweet lookup returned full data alone and partial data inside the full workflow, which hid the Space link.
- A customer on the five-download pass hit the limit with four different files, because repeat downloads counted. The shop plugin's suggested fix didn't work when tested.
- Timeouts to the AWS Lightsail database stopped after retry on fail was turned on.

**What I'd change**

- Make the download an asynchronous job: queue it, return at once and notify when the file is ready.
- Show chunk progress to the host, since chunk count is known before the download starts.
- Count downloads by unique file in the app's own database instead of relying on the plugin's limit.
- Put a unique key on Space ID so the database, not the workflow, prevents duplicates.

**Patterns:** Event-driven bot · Permission by ownership · Rate-limit fallback · Duplicate check · HLS chunk download · Freemium preview · Usage passes

> "Only the host or a co-host could request the audio, because it's their conversation. I built that rule into the bot, so owning the audio was the access check."

![SpaceDownloadr diagram](diagrams/25-spacedownloadr.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  M[Bot tagged on a tweet] --> V{Mentions bot, unanswered,<br/>contains a Space?}
  V -- No --> X[Stop]
  V -- Yes --> D[(MySQL: check for existing Space ID)]
  D -- new --> L[Twitter lookup<br/>second path if rate limited]
  L --> H{Host or co-host,<br/>follows the bot?}
  H -- No --> X
  H -- Yes --> E[Downloader endpoint<br/>audio chunks to MP3]
  W[Link pasted on website] --> E
  E --> P[Download page<br/>20% preview]
  P --> C[Single purchase or monthly pass]
  C --> F[MP3 and host dashboard]
```

</details>

#### Community & Social Publishing

*Two n8n flows that kept Incluzion's channels active: classified tweets posted into the community, and a job-count summary written for LinkedIn.*

<sub>Source: n8n screen recording (Oct 24, 2021), n8n community threads (Oct 2021 to Jan 2022); diagram redrawn from them · Built the n8n workflows</sub>

**Problem**

A new community needs activity, and a job board needs people to know what was added. The content already existed as tweets about job searching and as counts in the job data.

**Design**

- **Tweets to community:** a schedule searches a Twitter topic, a function keeps new tweets, and they go through one at a time.
- **Filter first:** a condition skips unwanted tweets before any classifier call, and wait steps pace the rest.
- **Train as it runs:** each tweet that passes is sent to MonkeyLearn as training data, then classified.
- **Publish:** matching tweets are posted to WordPress as activity in a community group. Staging copies of the POST step sit beside the live one. A December 26, 2021 execution list shows the flow still running by schedule.
- **Jobs to LinkedIn:** a summary lists total remote jobs, startups, jobs added in 24 hours and a count per category, with a link to the board.

**What the data showed**

| Measure | Value |
| --- | --- |
| Remote jobs in the January 13, 2022 summary | 3,667 |
| VC-backed startups in the same summary | 864 |
| Jobs added in the previous 24 hours | 303 |
| Sum of the category counts | 3,662 |

The category counts come to 5 fewer than the total, so the summary wasn't reconciled before it was written.

**What broke**

- Twitter search, also used by the jobs flows, returned shortened text, which would have cut the words the classifier needed. The full text needs the extended tweet mode.
- LinkedIn posts worked as a person and failed as the organization with a 403. The app lacked the organization posting permission, which required LinkedIn's Marketing Developer Platform.

**What I'd change**

- Check the total against the category counts before posting.
- Attribute each community post to its author with a link, and remove it when the tweet is deleted.
- Request the LinkedIn organization permission before building the flow.
- Review training data before it is uploaded, so the model doesn't learn from unchecked tweets.

**Patterns:** Content syndication · Text classification · Filter before paid calls · Human-readable reporting · API permission scopes

> "The LinkedIn flow worked for a person and failed for the company page. It wasn't a bug, it was a missing permission. Scopes belong in the design, before anything is built."

![Community and social publishing diagram](diagrams/29-community-social-publishing.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  T[Schedule: tweets on a topic] --> N[Keep new tweets,<br/>one at a time]
  N --> F{Filtered out?}
  F -- Yes --> N
  F -- No --> U[Send text to MonkeyLearn<br/>as training data]
  U --> K[Classify text]
  K --> R{Right label?}
  R -- No --> N
  R -- Yes --> P[POST to WordPress:<br/>community group activity] --> N
  J[Job board totals] --> S[Build summary: total, new today,<br/>count by category]
  S --> L[LinkedIn post]
  L --> O{Post as}
  O -- Person --> OK[Published]
  O -- Organization --> X[403: permission missing]
```

</details>

### Domain 3 · Product specification

#### Split Placement Network

*Feature specification for a two-sided recruiter marketplace inside the job board, where one recruiter owns the job and another supplies the candidate and they split the fee.*

<sub>Source: Lucid · "Split Placement Network" (screens annotated with field specs) · [Open original](https://lucid.app/lucidchart/747d37fe-885c-4de7-83c1-04ccff6cdd51/edit)</sub>

**Problem**

Extend an existing job board into a marketplace without forking it. Two personas, the job recruiter and the candidate recruiter, need different views of the same job record.

**Design**

- A single checkbox field (`Split Placement`, Yes/No) on the new-job form routes the job. Yes skips payment and publishes to the split board; No follows the normal flow.
- The split board is a filtered view of the normal board, not a separate system.
- Candidate recruiters get three tabs: Marketplace, My Saved Jobs, My Candidates. Job detail modals show the description plus a Job Insights tab for owner announcements and Q&A.
- Job owners get a dashboard with applications per job, a public notes field, and counts for submitted, interviewed and rejected candidates.
- Social proof on each job: how many recruiters are working it, and how many from your firm.

**Patterns:** Role-based views · Feature flag on record · Marketplace design · Requirements spec

> "I reused the job object and changed behavior with one flag. Less code, one source of truth, and the marketplace inherits every fix to the base board."

![Split Placement Network diagram](diagrams/14-split-placement-network.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  N[New job form] --> F{Split placement?}
  F -- No --> P[Normal flow<br/>payment, standard board]
  F -- Yes --> S[Skip payment<br/>confirmation screen]
  S --> O[(Job order #)]
  O --> SB[Split placement board<br/>filtered view of main board]
  SB --> CR[Candidate recruiter<br/>Marketplace · Saved · Candidates]
  CR --> M[Job modal<br/>Description · Insights Q&A]
  M --> SUB[Submit candidate]
  O --> JR[Job owner dashboard<br/>applications · notes · funnel counts]
  SUB --> JR
```

</details>

### Domain 4 · Revenue architecture

#### Segmented GTM Funnel

*Go-to-market design that routes each customer segment to the product configuration and pricing tier that fits its existing tooling.*

<sub>Source: Lucid · "Sales Funnel" · [Open original](https://lucid.app/lucidchart/53c02ce6-1d3d-413c-b8e2-ef6fe946968d/edit)</sub>

**Problem**

Buyers ranged from a single hiring company to VC funds and chambers of commerce. A fund that already pays for Getro needs a different offer than one that does not.

**Design**

- Five segments, each with its own outreach email: VC fund using Getro, VC fund without Getro, chamber of commerce, trade organization, single company.
- Getro customers get jobs imported into the Incluzion board only. Everyone else also gets a white-label board for their own members or portfolio.
- Single companies choose a free post, a paid post (\$225 to \$275), or a subscription: job wrapping at \$100/mo, or multi-post tiers at \$150, \$290 and \$700/mo.
- Outreach was owned by named reps per segment, so pipeline could be tracked by owner.

**Patterns:** ICP segmentation · Tiered pricing · Packaging by integration state

> "The segmentation key was the prospect's existing stack. Product packaging followed from what they already had integrated."

![Segmented GTM Funnel diagram](diagrams/15-segmented-gtm-funnel.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  O[Segmented outreach] --> V1[VC fund<br/>uses Getro]
  O --> V2[VC fund<br/>no Getro]
  O --> C[Chamber of commerce]
  O --> T[Trade org]
  O --> S[Single company]
  V1 --> I1[Import to Incluzion board only]
  V2 --> I2[Import + white-label board]
  C --> I2
  T --> I2
  S --> P{Plan}
  P --> P1[Free post]
  P --> P2[Paid post $225–275]
  P --> P3[Subscription<br/>$100 · $150 · $290 · $700 /mo]
```

</details>

### Domain 5 · Lifecycle automation

#### Speed-to-Lead Automation

*Multi-channel nurture and booking workflow built in GoHighLevel for a client's appointment-based service business, from opt-in to the day of the appointment.*

<sub>Source: Lucid · "Client Lead Flow" (client names removed here) · [Open original](https://lucid.app/lucidchart/2cb266cb-a162-4fe5-a69f-405bd2e893aa/edit)</sub>

**Problem**

Leads from paid social went cold within hours. The client needed every lead contacted fast, without texting people at night, and every booking confirmed so no-shows dropped.

**Design**

- Two branches keyed on the event trail: opted in only, or opted in and booked.
- Opt-in branch: SMS at 10 minutes, email at 5, booking link at 1, then 130 minutes, 24 hours, 2 days, 4 days, 7 days, ending with a waitlist close-out message.
- Booking-request branch: SMS at 8 minutes, held to 7:30 AM if outside business hours, then 24, 48 and 72 hour follow-ups.
- Confirmed branch: instant SMS and email, then reminders at 48 hours, 24 hours with a reply-YES confirmation, and 75 minutes with directions.
- Inbound calls exit the sequence so a lead who already called is not texted.

**Patterns:** Event-driven workflow · Business-hours guard · Exit conditions · SMS + email orchestration · GoHighLevel

> "Every step has a trigger, a wait, a channel and an exit. The quiet-hours rule and the call-in exit are what keep a sequence like this from feeling automated."

![Speed-to-Lead Automation diagram](diagrams/16-speed-to-lead-automation.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  L[Lead opt-in] --> Q{Booked?}
  Q -- No --> A1[SMS +10m] --> A2[Email +5m] --> A3[Booking link +1m]
  A3 --> A4[Nudges: 130m · 24h · 2d · 4d · 7d] --> A5[Waitlist close-out]
  Q -- Requested --> B1[SMS +8m<br/>or 7:30 AM next day] --> B2[24h · 48h · 72h follow-ups]
  Q -- Confirmed --> C1[Confirm SMS + email] --> C2[48h reminder] --> C3[24h reply-YES] --> C4[75m directions]
  L -. inbound call .-> X[Exit sequence]
```

</details>

### Domain 6 · Operating model

#### Incluzion Operating Model

*Function map for the company: which person or contractor owned each product surface, channel and back-office process.*

<sub>Source: Lucid · "INCLUZION ROLES" · [Open original](https://lucid.app/lucidchart/3ce7a358-b36a-4947-81e3-ec5cfadf6425/edit)</sub>

**What it shows**

- Product surfaces: remote jobs board, community, learning platform, FlexWorkTV video series, and a Fiverr profile import feeding a profile and post creation API.
- Growth: lead sourcing, business development, email outreach, influencer marketing, TikTok and Instagram video, Clubhouse rooms.
- Back office: grants with automated submission, operations, onboarding, HR and hiring.
- AI development tied directly to the jobs board.

**Patterns:** RACI-style ownership · Org design · Contractor model

> "Architecture includes who runs it. I mapped each system to an owner before we built, so nothing shipped without someone accountable."

![Incluzion Operating Model diagram](diagrams/17-incluzion-operating-model.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart LR
  I((Incluzion)) --> P[Product]
  I --> G[Growth]
  I --> O[Operations]
  P --> P1[Jobs board + AI dev]
  P --> P2[Community]
  P --> P3[Learning platform]
  P --> P4[FlexWorkTV]
  G --> G1[Lead sourcing · Biz dev]
  G --> G2[Email · Influencer · Video]
  O --> O1[Grants + auto-submission]
  O --> O2[Ops · Onboarding · HR]
```

</details>

## Pay Cell Systems Inc.: prepaid wireless payments

<sub>c. 2011 to 2014 · President</sub>

A payments platform that let prepaid wireless subscribers refill airtime by phone, text, web, app or in-store kiosk, settled through card gateways and fulfilled through airtime distributor APIs. Redrawn diagrams sit beside each record; the originals are below each one.

### Domain A · Multi-party platform & revenue architecture

#### Cell Pay Distribution Platform

*A white-label payment layer that sits between subscribers, wireless retailers, airtime distributors (ISOs, master dealers) and the carriers' airtime systems, with money and airtime moving on separate rails.*

<sub>Source: 8 original diagrams (Lucidchart and Visio exports)</sub>

**Problem**

Small wireless stores could only take refill payments at the counter. Distributors held the airtime accounts and the carrier relationships, retailers held the customers, and nobody had a channel for paying after hours.

**Design**

- Four subscriber channels (phone, text, web, app) converge on one Cell Pay transaction service. The subscriber's number is validated before payment.
- Card payment settles to the merchant of record (retailer or distributor) through the gateway credentials they configure in Cell Pay: Authorize.net, Stripe or PayPal. Cell Pay never holds the funds.
- Airtime moves separately. Cell Pay pulls the PIN from the distributor's own airtime account (Emida, Z-Prepay, Prepay Nation) and loads it on the subscriber's number.
- Three integration modes: retailer-only (retailer loads airtime through its own Epay portal on payment notice), distributor direct, and TSP / ISO, where the ISO sets one dealer rate (for example 6%) and earns override margin above it.
- Onboarding is a 10-step flow: the distributor supplies gateway and airtime API credentials and discount rates, gets a branded retailer sign-up form, and each retailer receives a hotline number, a cellpay.us domain, app setup and an admin panel.
- Revenue: \$1 to \$2 convenience fee per transaction plus \$14.95 per month per retailer. The pitch to carriers was a 15 to 25% lift in volume.
- A carrier taxonomy (GSM vs CDMA, Tier 1 carriers, Tier 2 MVNOs) drove which carriers could share fulfillment logic.

**Patterns:** Multi-tenant SaaS · Merchant-of-record design · Partner API credentials · Revenue share model · Channel partner onboarding

> "I kept funds and inventory on separate rails. The retailer or distributor stayed merchant of record, so we avoided money-transmitter exposure, and the platform only orchestrated."

![Cell Pay Distribution Platform diagram](diagrams/18-cell-pay-distribution-platform.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  S[Subscriber] --> C{{Phone · Text · Web · App}}
  C --> CP[Cell Pay<br/>number validation + orchestration]
  CP -- card auth --> G[Merchant's gateway<br/>Authorize.net · Stripe · PayPal]
  G -- funds --> M[(Retailer or distributor<br/>bank account)]
  CP -- pull PIN --> D[Distributor airtime account<br/>Emida · Z-Prepay · Prepay Nation]
  D --> T[Carrier / TSP]
  CP -- load airtime --> S
  CP -- fee $1–2 + $14.95/mo --> PC[Pay Cell Systems]
  D -- commissions --> R[Retailer]
```

</details>

**Originals**

<table>
<tr><td align="center" valign="top"><a href="pc/tsp-iso.jpg"><img src="pc/tsp-iso.jpg" alt="Cell Pay TSP and ISO configuration diagram" width="180"></a><br><sub>TSP / ISO configuration</sub></td><td align="center" valign="top"><a href="pc/distributor-direct.jpg"><img src="pc/distributor-direct.jpg" alt="Distributor direct integration diagram" width="180"></a><br><sub>Distributor direct integration</sub></td><td align="center" valign="top"><a href="pc/distributor-boss.jpg"><img src="pc/distributor-boss.jpg" alt="Distributor integration diagram, Boss variant" width="180"></a><br><sub>Distributor integration (Boss)</sub></td><td align="center" valign="top"><a href="pc/distributor-airnet.jpg"><img src="pc/distributor-airnet.jpg" alt="Distributor integration diagram, Air Net variant" width="180"></a><br><sub>Distributor integration (Air Net)</sub></td></tr>
<tr><td align="center" valign="top"><a href="pc/distributor-setup.jpg"><img src="pc/distributor-setup.jpg" alt="Distributor and retailer setup flow" width="180"></a><br><sub>Distributor and retailer setup</sub></td><td align="center" valign="top"><a href="pc/retailer-gateway.jpg"><img src="pc/retailer-gateway.jpg" alt="Retailer gateway integration with Stripe, Authorize.net and PayPal" width="180"></a><br><sub>Retailer gateway integration</sub></td><td align="center" valign="top"><a href="pc/hotline-model.jpg"><img src="pc/hotline-model.jpg" alt="IVR hotline distribution model" width="180"></a><br><sub>IVR hotline distribution model</sub></td><td align="center" valign="top"><a href="pc/carrier-taxonomy.jpg"><img src="pc/carrier-taxonomy.jpg" alt="Carrier technology taxonomy" width="180"></a><br><sub>Carrier taxonomy</sub></td></tr>
</table>

### Domain B · Payment channels

#### Pay-by-Phone IVR

*A 24-hour payment hotline that takes a card payment, buys airtime from the distributor API, and either credits the account or reads back a refill PIN, with per-carrier handling and recovery paths.*

<sub>Source: 5 original call-flow diagrams, built on Ifbyphone</sub>

**Problem**

Nine carriers, two fulfillment types and a caller who can hang up at any step. The flow had to stay short, survive slow upstream APIs, and recover abandoned payments.

**Design**

- Configuration lives outside the call flow: per-company processing fee, Authorize.net login and transaction key, airtime distributor credentials, customer service number and alert email.
- Every call writes one call-detail record (caller ID, carrier, wireless number, price, gateway transaction ID and status, total, PIN). That record later powers PIN retrieval.
- Airtime is purchased through the SoftGate `CellularVoucherPurchase` XML request.
- Two fulfillment branches: real-time reload carriers (T-Mobile, AT&T, Boost) get "payment added"; PIN carriers (Simple Mobile, H2O, Page Plus, Virgin, Airvoice, Cricket) get the PIN read back with carrier-specific load instructions, plus an SMS copy.
- Auto-loading via "click to servo" runs asynchronously. If the response is not back when the caller asks, the IVR plays hold music until it arrives instead of failing.
- Error branches separate "card charged, airtime failed" (transfer to customer service) from "PIN delayed" (callback promise), so a charge is never left unexplained.
- Abandonment recovery: a hangup after choosing an amount triggers an SMS with a fee-waiver promo code. Promo codes also toggle the processing fee.
- Retail attribution: callers enter a store referral code (first letters of the store name), so each payment is credited to the store that activated the line.

**Patterns:** IVR / telephony · Authorize.net · XML API · Async fulfillment · Failure-path design · Attribution

> "The hardest part was the partial-failure case: card approved, airtime not delivered. I gave it its own branch, its own script and a human handoff."

![Pay-by-Phone IVR diagram](diagrams/19-pay-by-phone-ivr.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  A[Caller dials hotline] --> B[Store or promo code]
  B --> C[Carrier · number · amount]
  C --> D{Accept fee?}
  D -- No --> X[Goodbye]
  D -- Hang up --> H[Recovery SMS<br/>with fee waiver code]
  D -- Yes --> E[Card → Authorize.net]
  E -- Declined --> X
  E -- Approved --> F[Airtime API purchase]
  F -- RTR carrier --> G[Payment added<br/>to account]
  F -- PIN carrier --> P[Read PIN + load steps<br/>SMS copy]
  F -- Error --> CS[Transfer to<br/>customer service]
  P -. async load .-> W[Hold until<br/>servo confirms]
```

</details>

**Originals**

<table>
<tr><td align="center" valign="top"><a href="pc/ivr-master.jpg"><img src="pc/ivr-master.jpg" alt="Master IVR flow with configuration, data model and SoftGate API" width="180"></a><br><sub>Master flow + data model</sub></td><td align="center" valign="top"><a href="pc/ivr-post-auth.jpg"><img src="pc/ivr-post-auth.jpg" alt="Post-authorization fulfillment and error handling" width="180"></a><br><sub>Post-auth fulfillment</sub></td><td align="center" valign="top"><a href="pc/ivr-promo.jpg"><img src="pc/ivr-promo.jpg" alt="IVR flow with promo code and hangup recovery" width="180"></a><br><sub>Promo + hangup recovery</sub></td><td align="center" valign="top"><a href="pc/ivr-referral.jpg"><img src="pc/ivr-referral.jpg" alt="IVR flow with store referral codes" width="180"></a><br><sub>Store referral codes</sub></td></tr>
<tr><td align="center" valign="top"><a href="pc/ivr-retailer.jpg"><img src="pc/ivr-retailer.jpg" alt="Retailer-branded IVR, two versions" width="180"></a><br><sub>Retailer-branded IVR v1 / v2</sub></td></tr>
</table>

#### Self-Service Payment Kiosk

*In-store kiosk software for airtime payments, phone and SIM sales, with a magnetic card reader, a bill acceptor, and the same airtime and messaging back end as the IVR.*

<sub>Source: 4 original diagrams (one program flowchart, three menu-tree versions)</sub>

**Problem**

An unattended screen in a store has to recover from walk-aways at every step and must never hold a half-entered card.

**Design**

- At start-up the program loads the service catalog from the site and subscribes to card-reader events, so a swipe can arrive at any point.
- Every step has its own inactivity timeout (5, 5, 3 and 1 minutes, then 30 seconds after the receipt) that returns to the start screen.
- A card swipe pre-fills the form; the program then asks only for CVV and ZIP.
- Cash path: the bill acceptor validates bills against the plan price, with a cancel that returns the cash and an option to keep overpayment as credit.
- The menu grew across three versions: v1 credit only, v2 adds cash, v3 adds a processing-fee consent screen and phone and SIM sales.
- Shared back end: Authorize.net for cards, the airtime API, and the SMS service for PIN and receipt delivery.

**Patterns:** Hardware events · State machine · Timeout handling · Shared services · Iterative releases

> "The kiosk and the IVR were two front ends on one set of services. Adding a channel meant a new UI, not a new payment stack."

![Self-Service Payment Kiosk diagram](diagrams/20-self-service-payment-kiosk.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
stateDiagram-v2
  [*] --> Init: load catalog, subscribe to card reader
  Init --> Menu
  Menu --> Provider: start pressed
  Provider --> Amount: carrier selected
  Amount --> Fee: amount chosen
  Fee --> Pay: fee accepted
  Fee --> Menu: declined
  Pay --> Card: swipe
  Pay --> Cash: insert bills
  Card --> Confirm: CVV + ZIP
  Cash --> Confirm: amount validated
  Confirm --> Receipt: approved, airtime loaded
  Receipt --> Menu: 30 s
  Provider --> Menu: 5 min idle
  Amount --> Menu: 5 min idle
  Pay --> Menu: 3 min idle
  Confirm --> Menu: 1 min idle
```

</details>

**Originals**

<table>
<tr><td align="center" valign="top"><a href="pc/kiosk-flow.jpg"><img src="pc/kiosk-flow.jpg" alt="Kiosk program flowchart" width="180"></a><br><sub>Program flowchart</sub></td><td align="center" valign="top"><a href="pc/kiosk-tree-v1.jpg"><img src="pc/kiosk-tree-v1.jpg" alt="Kiosk menu tree version 1" width="180"></a><br><sub>Menu tree v1</sub></td><td align="center" valign="top"><a href="pc/kiosk-tree-v2.jpg"><img src="pc/kiosk-tree-v2.jpg" alt="Kiosk menu tree version 2" width="180"></a><br><sub>Menu tree v2</sub></td><td align="center" valign="top"><a href="pc/kiosk-tree-v3.jpg"><img src="pc/kiosk-tree-v3.jpg" alt="Kiosk menu tree version 3" width="180"></a><br><sub>Menu tree v3</sub></td></tr>
</table>

#### Fulfillment & Card Authentication

*Two supporting designs: a payer-authentication handshake for the mobile app, and an automated dialer that loads PINs on carriers that had no API.*

<sub>Source: 1 UML sequence diagram, 1 dialer flow (original not shown; it contains a phone number)</sub>

**Card authentication**

The phone app posts to a payment gateway service, which looks up the card with Cardinal (a 3-D Secure provider) and redirects the user to enter verification. The gateway then authenticates and receives the values the back-end payment API needs. The app never touches the verification step.

**Automated dialer fulfillment**

- Some carriers accepted PINs only through their own phone menu. The dialer calls the carrier, waits, and sends DTMF tones to walk the menu: carrier prompt, phone number, confirmation, then the 16-digit PIN.
- Voice recognition listens for 25 seconds and classifies the four outcomes (valid or invalid number, valid or invalid PIN).
- Each outcome hangs up and sends its own success or failure email with number and PIN, so operations can fix failures by hand.

**Patterns:** 3-D Secure · UML sequence · Robotic process automation · Outcome classification

> "When a partner has no API, you automate the interface they do have. The dialer was RPA on a phone line, years before that had a name."

![Fulfillment & Card Authentication diagram](diagrams/21-fulfillment-and-card-authentication.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
sequenceDiagram
  actor U as User
  participant A as Phone app
  participant G as Gateway service
  participant C as Cardinal (3-D Secure)
  U->>A: Submit payment
  A->>A: Open browser
  A->>G: POST payment info
  G->>C: Lookup
  C-->>G: Redirect URL
  G->>U: Redirect
  U->>C: Enter verification
  C-->>G: Redirect back
  G->>C: Authenticate
  C-->>G: Values for back-end API
```

</details>

**Originals**

<table>
<tr><td align="center" valign="top"><a href="pc/3ds-sequence.jpg"><img src="pc/3ds-sequence.jpg" alt="Card authentication sequence diagram" width="180"></a><br><sub>Authentication sequence</sub></td></tr>
</table>

### Domain C · Early product design

#### Dealer Portal Roadmap

*Whiteboard roadmap for Prepaid-Wireless-Dealers.com, a hub for independent wireless dealers, with each workstream scoped and costed.*

<sub>Source: whiteboard photo, Pay Cell Systems office</sub>

**Problem**

Cell Pay solved payments, but dealers also needed suppliers, messaging, support and reporting. The team needed one view of what to build, buy or white-label next, and what each would cost.

**Design**

- Content and community: news feeds, a supplier directory (master dealers, phones, accessories, SIMs, unlocking, repair) and forums, costed at \$650.
- Messaging: finish the mass-text service, \$800 to build, priced at 4 cents per message.
- Data services: number and PIN validators sold in bulk, with per-validation pricing worked out on the board.
- Build vs buy: hosted IVR and the call center marked "find company" and "find white label" rather than build. The call center was modeled as SaaS with activation, login, FAQs, a \$150 monthly fee and overage.
- Channels: a mobile app at \$2,300, forwarded mail, and a POS system for activations and airtime.
- Partner layer: front-end reporting for ISOs, plus AdSense and affiliate revenue.

**Patterns:** Product roadmap · Build vs buy · Cost estimation · Unit pricing · Partner reporting

> "Each box had a price and a sourcing decision. Half the roadmap was integrate or white-label, which kept the build budget for the parts that were ours."

![Dealer Portal Roadmap diagram](diagrams/22-dealer-portal-roadmap.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart TD
  P((Prepaid-Wireless-Dealers.com))
  P --> C1[Content<br/>news · supplier links · forums $650]
  P --> C2[Messaging<br/>mass text $800 · 4¢/msg]
  P --> C3[Data services<br/>number + PIN validators]
  P --> C4[Buy / white-label<br/>hosted IVR · call center SaaS $150/mo]
  P --> C5[Channels<br/>mobile app $2,300 · POS]
  P --> C6[Partners<br/>ISO reporting · ads · affiliates]
```

</details>

**Original**

<table>
<tr><td align="center" valign="top"><a href="pc/whiteboard-roadmap.jpg"><img src="pc/whiteboard-roadmap.jpg" alt="Whiteboard roadmap for Prepaid-Wireless-Dealers.com" width="180"></a><br><sub>Roadmap whiteboard</sub></td></tr>
</table>

#### Feature Marketplace Sketch

*Whiteboard design for a Twitter-driven marketplace where buyers pay recording artists for guest features, with escrow and file delivery.*

<sub>Source: whiteboard photo</sub>

**Design**

- Separate buyer and seller sign-ups, each auto-following the brand accounts and announced with a tweet.
- Artist profiles with a request path that reaches the artist by email, inbox or Twitter direct message.
- When the artist agrees, the buyer's payment goes into escrow. Funds release when the artist marks the work complete.
- Delivered audio lands in a shared Dropbox, and a closing tweet tags buyer, seller and artist as social proof.

**Patterns:** Two-sided marketplace · Escrow · Social as event bus

> "Every state change emits a public event. The marketing was a side effect of the workflow."

![Feature Marketplace Sketch diagram](diagrams/23-feature-marketplace-sketch.svg)

<details>
<summary>Diagram source (Mermaid)</summary>

```text
flowchart LR
  B[Buyer sign-up] --> L[Browse artists]
  SE[Seller sign-up] --> P[Artist profile]
  L --> R[Request feature]
  P --> R
  R --> A{Artist agrees?}
  A -- Yes --> E[(Escrow)]
  E --> D[Artist delivers<br/>to Dropbox]
  D --> T[Release funds<br/>+ announce tweet]
```

</details>

**Original**

<table>
<tr><td align="center" valign="top"><a href="pc/whiteboard-marketplace.jpg"><img src="pc/whiteboard-marketplace.jpg" alt="Whiteboard sketch of the feature marketplace" width="180"></a><br><sub>Whiteboard</sub></td></tr>
</table>

## Held back from the portfolio

- **API flowchart example**: Lucid's stock REST template, not original work.
- **Blank diagram**: empty file.
- **FB Lead Gen Flow**: relies on multiple warmed Facebook accounts behind proxies for outreach. That pattern breaks Meta's terms, and a reviewer at a SaaS or platform company would read it as a risk. The GroupTrack → webhook → Bardeen → GHL enrichment chain inside it is sound and could be redrawn on its own.
- **Automated dialer original**: described above but not shown, because the diagram contains a real wireless number used in testing.
- Client contact first names and the business street address in the lead-flow diagram are left out of this page. The original Lucid file still contains them; scrub it before sharing that link externally.

---

<sub>Original Lucid links open only for accounts with access to the files. Redrawn diagrams on this page are the shareable versions.</sub>
