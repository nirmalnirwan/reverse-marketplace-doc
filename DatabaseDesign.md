# Database Design

## Document Purpose

This document defines the initial database design for the Reverse Bidding Marketplace Platform.

The design is based on the Business Case, PRD, Requirements, and User Stories. It is intended to guide backend implementation, API design, testing, and future database migrations.

## Design Goals

- Support buyer, seller, premium seller, and admin workflows.
- Support email/password login and Google authentication.
- Keep authentication separate from marketplace trust verification.
- Support buyer requests, seller bids, bid comparison, and bid acceptance.
- Support categories for request and seller matching.
- Support in-platform chat linked to requests and bids.
- Support ratings, feedback, reporting, and moderation.
- Support seller subscription status and future payment integration.
- Preserve audit records for important account and moderation actions.

## Database Style

The recommended database model is relational.

Recommended database engine for implementation:

- PostgreSQL for production.
- SQLite or PostgreSQL for local development, depending on the chosen backend stack.

The design can also be adapted to SQL Server or MySQL if the implementation stack requires it.

## Naming Conventions

- Table names use plural snake_case.
- Primary keys use `id`.
- Foreign keys use `{table_singular}_id`.
- Timestamps use `created_at`, `updated_at`, and where needed `deleted_at`.
- Status fields use clear enum-style values.
- Money values should use fixed precision decimal types, not floating point.

## Entity Relationship Overview

```mermaid
erDiagram
    users ||--o{ auth_identities : has
    users ||--o{ contact_verifications : verifies
    users ||--o| buyer_profiles : has
    users ||--o| seller_profiles : has
    users ||--o{ buyer_requests : creates
    users ||--o{ bids : submits
    users ||--o{ ratings : gives
    users ||--o{ user_reports : reports
    users ||--o{ moderation_actions : reviewed_by
    users ||--o{ notifications : receives

    seller_profiles ||--o{ seller_categories : serves
    categories ||--o{ seller_categories : selected_in
    categories ||--o{ buyer_requests : classifies
    categories ||--o{ categories : parent_of

    buyer_requests ||--o{ bids : receives
    buyer_requests ||--o{ conversations : has
    buyer_requests ||--o{ request_attachments : includes
    buyer_requests ||--o{ request_status_history : tracks

    bids ||--o{ conversations : relates_to
    bids ||--o{ ratings : linked_to

    conversations ||--o{ chat_messages : contains
    conversations ||--o{ conversation_participants : includes
    users ||--o{ conversation_participants : participates

    subscription_plans ||--o{ seller_subscriptions : defines
    seller_profiles ||--o{ seller_subscriptions : owns

    user_reports ||--o{ moderation_actions : results_in
```

## Core Tables

### users

Stores the base account record for all platform users.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| email | varchar(255) | No | Unique when present |
| password_hash | varchar(255) | No | Required for email/password accounts |
| display_name | varchar(150) | Yes | Public or internal display name |
| primary_role | varchar(30) | Yes | `buyer`, `seller`, `admin` |
| status | varchar(30) | Yes | See user statuses |
| email_verified_at | timestamp | No | Trust verification timestamp |
| mobile_number | varchar(30) | No | Optional trust verification field |
| mobile_verified_at | timestamp | No | Trust verification timestamp |
| last_login_at | timestamp | No | Last successful login |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |
| deleted_at | timestamp | No | Soft delete timestamp |

Notes:

- A user may be a buyer, seller, or admin.
- A future decision is needed on whether one account can act as both buyer and seller. The schema supports this by allowing both profile tables to reference the same user.
- `password_hash` is nullable because Google-only accounts may not have a local password.

### auth_identities

Stores login methods connected to a user account.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| user_id | uuid | Yes | FK to `users.id` |
| provider | varchar(50) | Yes | `local`, `google` for MVP |
| provider_user_id | varchar(255) | No | External provider subject/user ID |
| provider_email | varchar(255) | No | Email returned by provider |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

Constraints:

- Unique `(provider, provider_user_id)` when `provider_user_id` is present.
- A user can have multiple identities, such as local and Google.

Future providers:

- Facebook.
- Apple.
- Microsoft.

### contact_verifications

Stores verification attempts and completed verification events for email or mobile.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| user_id | uuid | Yes | FK to `users.id` |
| verification_type | varchar(20) | Yes | `email`, `mobile` |
| target_value | varchar(255) | Yes | Email address or mobile number |
| status | varchar(30) | Yes | `pending`, `verified`, `expired`, `failed` |
| attempts_count | integer | Yes | Default `0` |
| expires_at | timestamp | Yes | Expiration timestamp |
| verified_at | timestamp | No | Completion timestamp |
| created_at | timestamp | Yes | Creation timestamp |

Notes:

- Verification codes or tokens should be stored hashed if stored at all.
- This table supports auditability for trust verification.

### buyer_profiles

Stores buyer-specific profile information.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| user_id | uuid | Yes | FK to `users.id`, unique |
| full_name | varchar(150) | Yes | Buyer name |
| location_text | varchar(255) | No | Human-readable location |
| city | varchar(100) | No | Optional structured location |
| region | varchar(100) | No | Optional structured location |
| country | varchar(100) | No | Optional structured location |
| rating_average | decimal(3,2) | No | Cached rating average |
| rating_count | integer | Yes | Default `0` |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

### seller_profiles

Stores seller-specific profile information.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| user_id | uuid | Yes | FK to `users.id`, unique |
| business_name | varchar(180) | Yes | Seller or business name |
| description | text | No | Seller profile description |
| service_location_text | varchar(255) | No | Human-readable service area |
| city | varchar(100) | No | Optional structured location |
| region | varchar(100) | No | Optional structured location |
| country | varchar(100) | No | Optional structured location |
| status | varchar(30) | Yes | `active`, `restricted`, `suspended` |
| rating_average | decimal(3,2) | No | Cached rating average |
| rating_count | integer | Yes | Default `0` |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

## Category Tables

### categories

Stores product and service categories.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| parent_category_id | uuid | No | Self FK to `categories.id` |
| name | varchar(150) | Yes | Category name |
| slug | varchar(180) | Yes | Unique URL-safe identifier |
| description | text | No | Optional admin description |
| sort_order | integer | Yes | Display order |
| is_active | boolean | Yes | Category availability |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

MVP categories:

- Properties and real estate.
- Vehicles and automotive.
- Electronics and appliances.
- Mobiles, tablets, and accessories.
- Computers, laptops, and software.
- Home and furniture.
- Fashion, clothing, and accessories.
- Beauty, health, and personal care.
- Education, tutoring, and training.
- Professional services.
- Home repair, maintenance, and trades.
- Events, catering, and hospitality.
- Sports, fitness, and outdoor equipment.
- Baby, kids, and toys.
- Agriculture, garden, and outdoor supplies.
- Business supplies and office equipment.
- Travel and transport services.
- Others.

Notes:

- Parent categories are required for MVP.
- Subcategories can be added later using `parent_category_id`.

### seller_categories

Maps sellers to the categories they serve.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| seller_profile_id | uuid | Yes | FK to `seller_profiles.id` |
| category_id | uuid | Yes | FK to `categories.id` |
| created_at | timestamp | Yes | Creation timestamp |

Constraints:

- Unique `(seller_profile_id, category_id)`.

## Request and Bidding Tables

### buyer_requests

Stores buyer product or service requests.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| buyer_id | uuid | Yes | FK to `users.id` |
| category_id | uuid | Yes | FK to `categories.id` |
| title | varchar(200) | Yes | Request title |
| description | text | Yes | Request details |
| location_text | varchar(255) | Yes | Human-readable location |
| city | varchar(100) | No | Optional structured location |
| region | varchar(100) | No | Optional structured location |
| country | varchar(100) | No | Optional structured location |
| budget_min | decimal(12,2) | No | Optional budget lower bound |
| budget_max | decimal(12,2) | No | Optional budget upper bound |
| currency_code | char(3) | Yes | Example: `NZD`, `AUD`, `USD` |
| expected_timeline | varchar(150) | Yes | MVP timeline text |
| status | varchar(30) | Yes | See request statuses |
| awarded_bid_id | uuid | No | FK to `bids.id` after acceptance |
| published_at | timestamp | No | When visible to sellers |
| closed_at | timestamp | No | When closed/cancelled/fulfilled |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |
| deleted_at | timestamp | No | Soft delete timestamp |

Notes:

- `awarded_bid_id` creates a reference to the winning bid after acceptance.
- The application must ensure the awarded bid belongs to the same request.

### request_attachments

Stores optional files or images attached to buyer requests.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| request_id | uuid | Yes | FK to `buyer_requests.id` |
| uploaded_by_user_id | uuid | Yes | FK to `users.id` |
| file_name | varchar(255) | Yes | Original or display name |
| file_url | text | Yes | Storage URL or object key |
| file_type | varchar(100) | No | MIME type |
| file_size_bytes | integer | No | File size |
| created_at | timestamp | Yes | Creation timestamp |

### request_status_history

Tracks request status changes.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| request_id | uuid | Yes | FK to `buyer_requests.id` |
| from_status | varchar(30) | No | Previous status |
| to_status | varchar(30) | Yes | New status |
| changed_by_user_id | uuid | No | FK to `users.id` |
| reason | text | No | Optional change reason |
| created_at | timestamp | Yes | Change timestamp |

### bids

Stores seller bids submitted to buyer requests.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| request_id | uuid | Yes | FK to `buyer_requests.id` |
| seller_id | uuid | Yes | FK to `users.id` |
| seller_profile_id | uuid | Yes | FK to `seller_profiles.id` |
| price_amount | decimal(12,2) | Yes | Bid amount |
| currency_code | char(3) | Yes | Should match request currency |
| message | text | Yes | Bid explanation |
| availability_text | varchar(150) | No | Availability information |
| estimated_timeline | varchar(150) | Yes | Delivery or completion timeline |
| terms | text | Yes | Bid terms |
| status | varchar(30) | Yes | See bid statuses |
| submitted_at | timestamp | Yes | Submission timestamp |
| accepted_at | timestamp | No | Acceptance timestamp |
| withdrawn_at | timestamp | No | Withdrawal timestamp |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

Constraints:

- A seller should not submit multiple active bids to the same request unless bid versioning is explicitly supported later.
- Suggested unique constraint for MVP: `(request_id, seller_profile_id)` where status is not `withdrawn`.

## Chat Tables

### conversations

Stores chat conversation containers.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| request_id | uuid | Yes | FK to `buyer_requests.id` |
| bid_id | uuid | No | FK to `bids.id` |
| status | varchar(30) | Yes | `open`, `closed`, `reported` |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

Notes:

- MVP chat should be linked to a request and optionally a bid.
- The exact rule for when chat becomes available remains an open product decision.

### conversation_participants

Stores users who can access a conversation.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| conversation_id | uuid | Yes | FK to `conversations.id` |
| user_id | uuid | Yes | FK to `users.id` |
| role_in_conversation | varchar(30) | Yes | `buyer`, `seller`, `admin` |
| joined_at | timestamp | Yes | Join timestamp |

Constraints:

- Unique `(conversation_id, user_id)`.

### chat_messages

Stores individual chat messages.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| conversation_id | uuid | Yes | FK to `conversations.id` |
| sender_user_id | uuid | Yes | FK to `users.id` |
| message_body | text | Yes | Message content |
| status | varchar(30) | Yes | `sent`, `edited`, `deleted`, `reported` |
| sent_at | timestamp | Yes | Sent timestamp |
| edited_at | timestamp | No | Edited timestamp |
| deleted_at | timestamp | No | Soft delete timestamp |

## Ratings and Feedback Tables

### ratings

Stores ratings and feedback after marketplace activity.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| request_id | uuid | Yes | FK to `buyer_requests.id` |
| bid_id | uuid | Yes | FK to `bids.id` |
| reviewer_user_id | uuid | Yes | FK to `users.id` |
| reviewee_user_id | uuid | Yes | FK to `users.id` |
| rating_score | integer | Yes | Recommended scale: 1 to 5 |
| feedback_text | text | No | Optional feedback |
| status | varchar(30) | Yes | `active`, `reported`, `hidden` |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

Constraints:

- Unique `(bid_id, reviewer_user_id)` to prevent duplicate ratings for the same interaction.

## Subscription Tables

### subscription_plans

Stores available seller plans.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| name | varchar(100) | Yes | Example: `Free`, `Premium` |
| plan_code | varchar(50) | Yes | Unique internal code |
| description | text | No | Plan description |
| monthly_price | decimal(12,2) | Yes | Can be `0.00` for free plan |
| currency_code | char(3) | Yes | Plan currency |
| monthly_bid_limit | integer | No | Null can mean unlimited |
| includes_market_insights | boolean | Yes | Feature flag |
| is_active | boolean | Yes | Availability |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

### seller_subscriptions

Stores a seller's current or historical subscription state.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| seller_profile_id | uuid | Yes | FK to `seller_profiles.id` |
| subscription_plan_id | uuid | Yes | FK to `subscription_plans.id` |
| status | varchar(30) | Yes | `active`, `trialing`, `expired`, `cancelled` |
| starts_at | timestamp | Yes | Start timestamp |
| ends_at | timestamp | No | End timestamp |
| trial_ends_at | timestamp | No | Trial end timestamp |
| external_subscription_id | varchar(255) | No | Future payment provider ID |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

Notes:

- Payment integration is not required for MVP.
- This table supports manual or mocked subscription state in MVP.

### bid_usage_periods

Tracks seller bid usage for free and premium limits.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| seller_profile_id | uuid | Yes | FK to `seller_profiles.id` |
| period_start | date | Yes | Usage period start |
| period_end | date | Yes | Usage period end |
| bid_count | integer | Yes | Number of submitted bids |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

Constraints:

- Unique `(seller_profile_id, period_start, period_end)`.

## Trust, Safety, and Admin Tables

### user_reports

Stores user-submitted reports for suspicious or inappropriate activity.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| reporter_user_id | uuid | Yes | FK to `users.id` |
| reported_user_id | uuid | No | FK to `users.id` |
| report_type | varchar(50) | Yes | `account`, `request`, `bid`, `message`, `rating` |
| target_table | varchar(80) | No | Table name for reported item |
| target_id | uuid | No | ID of reported item |
| reason | varchar(150) | Yes | Short reason |
| details | text | No | Additional explanation |
| status | varchar(30) | Yes | `open`, `reviewing`, `resolved`, `dismissed` |
| created_at | timestamp | Yes | Creation timestamp |
| updated_at | timestamp | Yes | Last update timestamp |

### moderation_actions

Stores admin moderation actions.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| report_id | uuid | No | FK to `user_reports.id` |
| admin_user_id | uuid | Yes | FK to `users.id` |
| target_user_id | uuid | No | FK to `users.id` |
| action_type | varchar(50) | Yes | `warn`, `restrict`, `suspend`, `hide_content`, `dismiss_report` |
| reason | text | Yes | Action reason |
| created_at | timestamp | Yes | Creation timestamp |

### audit_events

Stores important account, security, and marketplace events.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| actor_user_id | uuid | No | FK to `users.id` |
| event_type | varchar(100) | Yes | Example: `contact_changed`, `bid_accepted` |
| entity_type | varchar(80) | No | Related entity type |
| entity_id | uuid | No | Related entity ID |
| metadata_json | jsonb | No | Extra event data |
| ip_address | varchar(45) | No | Optional audit metadata |
| user_agent | text | No | Optional audit metadata |
| created_at | timestamp | Yes | Event timestamp |

Notes:

- Use `jsonb` in PostgreSQL.
- If using another database, use the closest JSON/document column type.

## Notification Tables

### notifications

Stores in-app notifications for MVP.

| Column | Type | Required | Notes |
| --- | --- | --- | --- |
| id | uuid | Yes | Primary key |
| user_id | uuid | Yes | FK to `users.id` |
| notification_type | varchar(80) | Yes | Example: `new_bid`, `chat_message`, `bid_accepted` |
| title | varchar(200) | Yes | Notification title |
| body | text | No | Notification body |
| target_table | varchar(80) | No | Related table |
| target_id | uuid | No | Related entity ID |
| read_at | timestamp | No | Read timestamp |
| created_at | timestamp | Yes | Creation timestamp |

Future notification channels:

- Email.
- SMS.
- Push notifications.

## Status Values

### User Status

- `pending_verification`
- `active`
- `restricted`
- `suspended`
- `closed`

### Request Status

- `draft`
- `open`
- `bidding_closed`
- `awarded`
- `fulfilled`
- `cancelled`

### Bid Status

- `submitted`
- `updated`
- `withdrawn`
- `shortlisted`
- `accepted`
- `rejected`
- `closed`

### Subscription Status

- `active`
- `trialing`
- `expired`
- `cancelled`

### Report Status

- `open`
- `reviewing`
- `resolved`
- `dismissed`

## Key Relationships

- One user can have one buyer profile.
- One user can have one seller profile.
- One user can have many authentication identities.
- One buyer can create many buyer requests.
- One buyer request belongs to one category.
- One buyer request can receive many bids.
- One seller can submit many bids.
- One buyer request can have one accepted bid.
- One request or bid can have many chat conversations.
- One conversation has many participants and messages.
- One completed bid can have ratings and feedback.
- One seller can have one active subscription at a time.
- One user can submit many reports.
- One admin can perform many moderation actions.

## Recommended Indexes

### users

- Unique index on `email`.
- Index on `status`.
- Index on `primary_role`.

### auth_identities

- Unique index on `(provider, provider_user_id)`.
- Index on `user_id`.

### categories

- Unique index on `slug`.
- Index on `parent_category_id`.
- Index on `is_active`.

### seller_categories

- Unique index on `(seller_profile_id, category_id)`.
- Index on `category_id`.

### buyer_requests

- Index on `buyer_id`.
- Index on `category_id`.
- Index on `status`.
- Index on `created_at`.
- Composite index on `(category_id, status)`.
- Composite index on `(city, region, status)` if structured location filtering is used.

### bids

- Index on `request_id`.
- Index on `seller_profile_id`.
- Index on `status`.
- Index on `submitted_at`.
- Composite index on `(request_id, status)`.

### conversations and messages

- Index on `conversations.request_id`.
- Index on `conversations.bid_id`.
- Index on `chat_messages.conversation_id`.
- Index on `chat_messages.sent_at`.

### ratings

- Index on `reviewee_user_id`.
- Index on `reviewer_user_id`.
- Unique index on `(bid_id, reviewer_user_id)`.

### notifications

- Index on `user_id`.
- Index on `(user_id, read_at)`.
- Index on `created_at`.

## Data Integrity Rules

- A buyer can only accept a bid attached to their own request.
- A seller cannot bid on closed, cancelled, fulfilled, or awarded requests.
- A bid can only be accepted once.
- A request can have only one awarded bid.
- Ratings must be linked to a completed or accepted marketplace interaction.
- Users can only access chat conversations where they are participants.
- Premium market insights must not expose unnecessary private user data.
- Repeated verified email or mobile changes should create audit events.

## Soft Delete Strategy

Use soft deletes for user-facing records where auditability matters:

- `users`
- `buyer_requests`
- `request_attachments`
- `chat_messages`

Avoid hard deletion for records needed for trust, safety, reporting, financial, or audit reasons.

## MVP Seed Data

Recommended initial seed data:

- Admin user.
- Free seller subscription plan.
- Premium seller subscription plan.
- Parent categories listed in this document.
- Default report reasons.
- Default notification types.

## Future Database Extensions

Future releases may add:

- Payment transactions.
- Payment provider webhooks.
- Buyer subscriptions.
- Paid request boosts.
- Escrow or platform-managed payments.
- Dispute resolution cases.
- Advanced fraud signals.
- Saved searches.
- Seller storefronts.
- Push notification device tokens.
- Location geocoding with latitude and longitude.
- Search indexing for full-text request discovery.

## Open Questions

- Should marketplace trust verification require email verification, mobile verification, or both?
- Should one user account be allowed to act as both buyer and seller?
- How many free bids should a free seller receive per month?
- Should chat be available before a seller submits a bid, after a bid is submitted, or only after buyer shortlisting?
- Which payment provider should be used when subscription payments are implemented?
- Should location matching use simple text fields for MVP or structured geolocation from the beginning?
