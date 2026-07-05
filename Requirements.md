# Requirements

## Document Purpose

This document defines the functional, non-functional, business, validation, and role-based requirements for the Reverse Bidding Marketplace Platform.

The requirements are based on the business case and product requirements document. They are written to guide design, development, testing, and future planning.

## Product Scope

The platform allows buyers to create product or service requests and allows sellers to compete by submitting bids. Buyers compare bids and select the best offer. Sellers can use free functionality or upgrade to premium features for greater access and market insights.

## MVP Scope

The MVP should prove the core marketplace workflow:

- Buyers can register using email/password or Google authentication, verify contact details, create requests, receive bids, chat with sellers, accept bids, and leave feedback.
- Sellers can register using email/password or Google authentication, verify contact details, create profiles, find relevant requests, submit bids, chat with buyers, and receive feedback.
- Admins can manage users, requests, bids, reports, categories, and moderation actions.
- The platform can represent seller subscription status.
- The platform can support basic trust and safety workflows.

## User Roles and Permissions

| Role | Description | Key Permissions |
| --- | --- | --- |
| Guest | Unauthenticated visitor | View public pages, register, log in |
| Buyer | User who creates requests | Manage own profile, create requests, view bids, chat, accept bids, leave feedback |
| Seller | User who submits bids | Manage seller profile, view relevant requests, submit bids, chat, receive feedback |
| Premium Seller | Seller with paid or trial subscription | Access premium seller features, higher bid limits, market insights |
| Admin | Platform operator | Manage users, requests, bids, categories, reports, subscriptions, and moderation |

## Functional Requirements

### Authentication and Account Management

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-001 | The system shall allow users to register as buyers. | Must |
| FR-002 | The system shall allow users to register as sellers. | Must |
| FR-003 | The system shall allow users to log in and log out. | Must |
| FR-004 | The system shall allow users to reset forgotten passwords. | Must |
| FR-005 | The system shall support email/password authentication for user registration and login. | Must |
| FR-006 | The system shall support Google authentication for user registration and login in the MVP. | Must |
| FR-007 | The system shall support email or mobile verification during registration or onboarding. | Must |
| FR-008 | The system shall store whether a user's email or mobile number is verified. | Must |
| FR-009 | The system shall separate authentication from marketplace trust verification. | Must |
| FR-009A | The system shall restrict repeated changes to verified email or mobile details. | Should |
| FR-009B | The system shall allow admins to review important verified contact changes. | Should |
| FR-009C | The system shall support admin-only access to administrative features. | Must |

### Buyer Profile Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-010 | The system shall allow buyers to create and update a buyer profile. | Must |
| FR-011 | The buyer profile should include name, contact details, location, and verification status. | Must |
| FR-012 | The system shall allow buyers to view their request history. | Must |
| FR-013 | The system should allow buyers to view their ratings and feedback. | Should |

### Seller Profile Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-014 | The system shall allow sellers to create and update a seller profile. | Must |
| FR-015 | The seller profile shall include business name, contact details, service location, and selected categories. | Must |
| FR-016 | The seller profile should include description, availability, rating, and feedback summary. | Should |
| FR-017 | The system shall allow sellers to view their submitted bids. | Must |
| FR-018 | The system shall allow sellers to view bid outcomes. | Must |
| FR-019 | The system shall show seller subscription status to the seller. | Must |

### Category Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-020 | The system shall support parent categories for buyer requests. | Must |
| FR-021 | The system shall allow buyers to select a category when creating a request. | Must |
| FR-022 | The system shall allow sellers to select categories they can serve. | Must |
| FR-023 | The system shall allow admins to create, update, activate, or deactivate categories. | Should |
| FR-024 | The system should support subcategories in a future release. | Future |

Initial parent categories:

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

### Buyer Request Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-025 | The system shall allow buyers to create product or service requests. | Must |
| FR-026 | A buyer request shall include title, description, category, location, and expected timeline. | Must |
| FR-027 | A buyer request should allow optional budget range. | Should |
| FR-028 | A buyer request should allow optional images or attachments. | Could |
| FR-029 | The system shall allow buyers to edit a request before bids are received. | Must |
| FR-030 | The system should restrict major request changes after bids are received. | Should |
| FR-031 | The system shall allow buyers to cancel, close, or mark a request as fulfilled. | Must |
| FR-032 | The system shall allow buyers to view all bids submitted for their own requests. | Must |
| FR-033 | The system shall track request status. | Must |

### Request Discovery and Matching Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-034 | The system shall show sellers requests that match their selected categories. | Must |
| FR-035 | The system should filter seller-visible requests by seller service location. | Should |
| FR-036 | The system should allow sellers to search or filter requests by category, location, status, and date. | Should |
| FR-037 | The system should notify sellers when relevant requests are created. | Should |

### Bidding Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-038 | The system shall allow sellers to submit bids on eligible buyer requests. | Must |
| FR-039 | A bid shall include price, message, availability, estimated delivery or completion time, and terms. | Must |
| FR-040 | The system shall prevent sellers from bidding on closed or fulfilled requests. | Must |
| FR-041 | The system shall allow sellers to edit or withdraw a bid before it is accepted. | Should |
| FR-042 | The system shall track bid status. | Must |
| FR-043 | The system shall notify buyers when a new bid is submitted. | Should |
| FR-044 | The system should enforce monthly bid limits for free sellers. | Should |
| FR-045 | The system should allow higher bid limits for premium sellers. | Should |

### Bid Comparison and Selection Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-046 | The system shall allow buyers to compare bids for their requests. | Must |
| FR-047 | Bid comparison shall display price, seller name, seller rating, location, message, timeline, and terms. | Must |
| FR-048 | The system should allow buyers to shortlist bids. | Should |
| FR-049 | The system shall allow buyers to accept one winning bid. | Must |
| FR-050 | The system shall update request and bid statuses when a bid is accepted. | Must |
| FR-051 | The system should notify losing sellers when a request is awarded or closed. | Should |

### Chat and Communication Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-052 | The system shall provide in-platform chat between buyers and sellers. | Must |
| FR-053 | Chat conversations shall be linked to a request or bid. | Must |
| FR-054 | The system shall retain chat history for moderation and support. | Must |
| FR-055 | Users shall be able to report suspicious or inappropriate chat messages. | Should |
| FR-056 | Admins should be able to review reported chat messages. | Should |

### Ratings and Feedback Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-057 | The system shall allow buyers to rate sellers after a request is completed. | Must |
| FR-058 | The system should allow sellers to provide feedback about buyers after completion. | Should |
| FR-059 | Ratings shall be linked to completed marketplace activity. | Must |
| FR-060 | The system shall calculate seller rating summaries. | Must |
| FR-061 | Users shall be able to report inappropriate or misleading feedback. | Should |
| FR-062 | Admins should be able to review reported ratings and feedback. | Should |

### Seller Subscription Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-063 | The system shall support free seller accounts. | Must |
| FR-064 | The system shall represent premium seller subscription status. | Must |
| FR-065 | The system should support premium seller trial status. | Could |
| FR-066 | Premium sellers should receive higher bid limits than free sellers. | Should |
| FR-067 | Premium sellers should access market insight features when data is available. | Should |
| FR-068 | The system should support integration with a payment provider in a future release. | Future |

### Premium Market Insight Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-069 | The system should provide premium sellers with competitor bid price insights where allowed. | Should |
| FR-070 | The system should provide average bid price ranges by category and location. | Could |
| FR-071 | Market insights shall not expose unnecessary personal or sensitive user data. | Must |
| FR-072 | Market insights should only be shown when enough bid data exists to be meaningful. | Should |

### Buyer Monetization Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-073 | Buyers shall be able to create requests for free during the initial MVP. | Must |
| FR-074 | The system should be designed to support future buyer request limits. | Future |
| FR-075 | The system should be designed to support future buyer subscriptions. | Future |
| FR-076 | The system should be designed to support future paid request boosts. | Future |

### Trust, Safety, and Fraud Prevention Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-077 | The system shall support user reporting for suspicious accounts, requests, bids, messages, or feedback. | Must |
| FR-078 | The system shall allow admins to review user reports. | Must |
| FR-079 | Admins shall be able to suspend or restrict accounts. | Must |
| FR-080 | The system should flag repeated account creation patterns. | Should |
| FR-081 | The system should flag spam bidding behavior. | Should |
| FR-082 | The system should flag unusual verified contact changes. | Should |
| FR-083 | The system shall record moderation actions. | Must |

### Admin Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-084 | Admins shall be able to view users. | Must |
| FR-085 | Admins shall be able to view buyer requests. | Must |
| FR-086 | Admins shall be able to view bids. | Must |
| FR-087 | Admins shall be able to view reports. | Must |
| FR-088 | Admins shall be able to manage categories. | Should |
| FR-089 | Admins shall be able to update user account status. | Must |
| FR-090 | Admins should be able to view subscription status. | Should |
| FR-091 | Admins should be able to search and filter records. | Should |

### Notification Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-092 | The system should notify buyers when a new bid is submitted. | Should |
| FR-093 | The system should notify sellers when a relevant request is created. | Should |
| FR-094 | The system should notify users when they receive chat messages. | Should |
| FR-095 | The system should notify sellers when their bid is accepted, rejected, or closed. | Should |
| FR-096 | MVP notifications may be in-app only. | Must |
| FR-097 | Email, SMS, and push notifications may be added in later releases. | Future |

## Business Rules

| ID | Rule |
| --- | --- |
| BR-001 | A buyer can only accept a bid submitted for one of their own requests. |
| BR-002 | A seller cannot submit a bid to a closed, cancelled, or fulfilled request. |
| BR-003 | A request should not allow unlimited major edits after bids have been submitted. |
| BR-004 | A rating should only be created after a marketplace interaction has reached a completed or accepted state. |
| BR-005 | A free seller may have monthly bid limits. |
| BR-006 | A premium seller may receive higher limits and additional insights. |
| BR-007 | Buyer-side monetization should not be enforced in the initial MVP unless the business decision changes. |
| BR-008 | Verified email or mobile details should not be changed repeatedly without review or restriction. |
| BR-009 | Admin moderation actions should be recorded for accountability. |
| BR-010 | Premium market insights should not reveal private user data unnecessarily. |

## Validation Rules

### User Validation

- Email addresses must use a valid email format.
- Mobile numbers must use a valid mobile number format for the supported region.
- Passwords must meet minimum security rules.
- Required profile fields must be provided before marketplace activity is allowed.

### Request Validation

- Request title is required.
- Request description is required.
- Request category is required.
- Request location is required.
- Expected timeline or deadline is required for MVP unless later made optional.
- Budget range must be numeric when provided.
- Request status must follow allowed status transitions.

### Bid Validation

- Bid price is required.
- Bid price must be numeric and greater than zero.
- Bid message is required.
- Estimated delivery or completion time is required.
- Bid status must follow allowed status transitions.
- A seller cannot bid on their own buyer request if both roles are supported by one account in the future.

### Chat Validation

- Chat messages cannot be empty.
- Chat messages must be linked to an eligible request or bid.
- Users can only access chat conversations they are part of.
- Reported messages must remain available for admin review.

### Rating Validation

- Rating score is required.
- Rating score must use the platform's selected rating scale.
- Feedback comments may be optional.
- Users cannot rate the same completed interaction multiple times unless the system supports updates.

## Status Definitions

### Request Statuses

- Draft: Request is being created and is not visible to sellers.
- Open: Request is visible and sellers can submit bids.
- Bidding Closed: Request is no longer accepting bids.
- Awarded: Buyer has accepted a winning bid.
- Fulfilled: Request has been completed.
- Cancelled: Buyer or admin has cancelled the request.

### Bid Statuses

- Submitted: Seller has submitted the bid.
- Updated: Seller has edited the bid before acceptance.
- Withdrawn: Seller has withdrawn the bid.
- Shortlisted: Buyer has marked the bid as a possible choice.
- Accepted: Buyer has selected the bid.
- Rejected: Bid was not selected.
- Closed: Request closed before the bid was accepted.

### User Statuses

- Pending Verification: User has registered but not completed verification.
- Active: User can use permitted marketplace features.
- Restricted: User has limited access due to policy, verification, or moderation reasons.
- Suspended: User cannot use marketplace features.
- Closed: Account has been closed.

## Non-Functional Requirements

### Security

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-001 | Passwords shall be stored using strong one-way hashing. | Must |
| NFR-002 | Admin features shall require authorized admin access. | Must |
| NFR-003 | Sensitive verification data shall not be publicly visible. | Must |
| NFR-004 | Important account and moderation actions shall be auditable. | Must |
| NFR-005 | The system should protect against common web security risks. | Must |

### Privacy

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-006 | Users shall only see information required for marketplace participation. | Must |
| NFR-007 | Market insights shall avoid exposing private buyer or seller identity details. | Must |
| NFR-008 | Chat history shall be handled as sensitive user communication. | Must |
| NFR-009 | Admin access to sensitive data should be limited to operational need. | Should |

### Performance

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-010 | Request browsing should load quickly for normal marketplace usage. | Should |
| NFR-011 | Bid comparison should load quickly for buyers. | Should |
| NFR-012 | Category and location filtering should be responsive. | Should |
| NFR-013 | The system should support growth in users, requests, bids, and messages. | Should |

### Reliability

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-014 | Bid submission and bid acceptance shall be handled consistently. | Must |
| NFR-015 | Users should not lose request, bid, chat, or rating data during normal usage. | Must |
| NFR-016 | Notification delivery should be reliable enough for marketplace workflows. | Should |
| NFR-017 | The system should preserve audit records for important actions. | Should |

### Usability

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-018 | Buyer request creation should be simple and guided. | Must |
| NFR-019 | Seller bid submission should be fast and clear. | Must |
| NFR-020 | Bid comparison should help buyers make decisions easily. | Must |
| NFR-021 | Admin review workflows should support efficient moderation. | Should |

### Maintainability

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-022 | The system should separate buyer, seller, bidding, chat, subscription, and admin concerns clearly. | Should |
| NFR-023 | Requirements should be traceable to future user stories, tasks, and tests. | Should |
| NFR-024 | Category, status, and subscription logic should be configurable where practical. | Should |

## Data Requirements

The platform shall store and manage the following core data:

- User accounts.
- Buyer profiles.
- Seller profiles.
- Contact verification records.
- Product and service categories.
- Buyer requests.
- Seller bids.
- Chat conversations and messages.
- Ratings and feedback.
- Subscription plans and subscription status.
- User reports.
- Moderation actions.
- Audit events.
- Notifications.

## Reporting and Metrics Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| MR-001 | The system should track number of registered buyers. | Should |
| MR-002 | The system should track number of registered sellers. | Should |
| MR-003 | The system should track number of buyer requests created. | Should |
| MR-004 | The system should track average bids per request. | Should |
| MR-005 | The system should track average time to first bid. | Should |
| MR-006 | The system should track request completion rate. | Should |
| MR-007 | The system should track seller win rate. | Should |
| MR-008 | The system should track free-to-premium seller conversion. | Should |
| MR-009 | The system should track fraud report rate. | Should |
| MR-010 | The system should track activity by category and location. | Should |

## MVP Acceptance Requirements

The MVP is acceptable when the following outcomes are possible:

- A buyer can register using email/password or Google authentication, verify contact details, create a categorized request, receive bids, compare bids, chat with sellers, accept a bid, and leave feedback.
- A seller can register using email/password or Google authentication, verify contact details, create a seller profile, discover relevant requests, submit bids, chat with buyers, track bid status, and receive feedback.
- An admin can view and manage core marketplace records and review reported or suspicious activity.
- The system can distinguish between free and premium seller status.
- The system can support basic reporting for marketplace activity.
- Core trust and safety workflows exist for verification, reporting, restriction, and moderation.

## Assumptions

- The MVP will start as a web platform.
- The MVP will support email/password authentication.
- The MVP will support Google authentication to reduce onboarding friction.
- Facebook, Apple, and Microsoft authentication are future options only if target users need them.
- Buyer usage will be free during the initial MVP.
- Payment processing is not required for the first MVP.
- Seller subscription status may initially be handled without full payment gateway integration.
- In-app notifications are acceptable for MVP.
- Email, SMS, and push notifications can be added later.
- Subcategories are useful but not required for the first MVP.
- Fraud detection will begin with basic rules and admin review rather than advanced automation.

## Open Questions

- Should the MVP require email verification, mobile verification, or both after external login?
- How many free bids should free sellers receive per month?
- Should premium sellers receive a free trial at launch?
- Should chat be available before a seller submits a bid, after a bid is submitted, or only after buyer shortlisting?
- Which product or service category should be used for the first pilot launch?
- Should one user account be allowed to act as both buyer and seller?
- When should buyer request limits or buyer subscriptions be introduced?
- Which payment provider should be used for seller subscriptions in a future release?

## Future Requirements

- Subcategory management.
- Payment processing for seller subscriptions.
- Buyer subscriptions and request limits.
- Paid request boosts.
- Escrow or platform-managed payments.
- Advanced seller analytics.
- AI-based bid suggestions.
- Automated fraud detection.
- Dispute resolution workflow.
- Native mobile applications.
- Multi-region and multi-country support.
