# User Stories

## Document Purpose

This document defines user stories for the Reverse Bidding Marketplace Platform. The stories are based on the Business Case, PRD, and Requirements documents.

The goal is to describe platform behavior from the perspective of users so the stories can later be converted into development tasks, acceptance tests, and release planning.

## Story Format

Stories use the following format:

As a [user role], I want [capability], so that [benefit].

Each story includes acceptance criteria to clarify when the story is complete.

## Priority Levels

- Must: Required for MVP.
- Should: Important but can be released after the core MVP if needed.
- Could: Useful enhancement if time and budget allow.
- Future: Planned for later releases.

## Epics

- Authentication and onboarding.
- Buyer request management.
- Seller profile and request discovery.
- Bidding and bid comparison.
- Chat and communication.
- Ratings and feedback.
- Subscriptions and market insights.
- Trust, safety, and moderation.
- Admin operations.
- Notifications and reporting.

## Authentication and Onboarding Stories

### US-001: Register with Email and Password

As a guest, I want to register with email and password, so that I can create a buyer or seller account.

Priority: Must

Acceptance criteria:

- The user can choose buyer or seller registration.
- The user can enter required account details.
- The system validates required fields.
- The system creates the account when valid details are provided.
- The user receives clear feedback if registration fails.

### US-002: Log In with Email and Password

As a registered user, I want to log in with email and password, so that I can access my account.

Priority: Must

Acceptance criteria:

- The user can enter email and password.
- The system authenticates valid credentials.
- The system rejects invalid credentials.
- The user is redirected to the correct dashboard after login.

### US-003: Log In with Google

As a guest or registered user, I want to log in with Google, so that I can access the platform quickly without creating another password.

Priority: Must

Acceptance criteria:

- The user can choose Google authentication.
- The system creates an account if the Google user is new.
- The system logs in the user if the Google account is already linked.
- The user can continue onboarding after Google authentication.
- Google login does not remove the need for marketplace trust verification where required.

### US-004: Verify Contact Details

As a buyer or seller, I want to verify my email or mobile number, so that other users and the platform can trust my account.

Priority: Must

Acceptance criteria:

- The user can verify email or mobile details.
- The system stores verification status.
- The system shows verification status where appropriate.
- Marketplace actions can require verification when needed.

### US-005: Reset Forgotten Password

As a registered user, I want to reset my password, so that I can recover access to my account.

Priority: Must

Acceptance criteria:

- The user can request a password reset.
- The system sends a reset link or code.
- The user can create a new password using a valid reset flow.
- Old reset links or codes cannot be reused after expiration.

### US-006: Limit Verified Contact Changes

As an admin, I want repeated verified email or mobile changes to be restricted or reviewed, so that suspicious account behavior can be reduced.

Priority: Should

Acceptance criteria:

- The system tracks changes to verified contact details.
- The system can restrict repeated changes.
- Admins can review important contact changes.
- The user receives clear guidance when a change is restricted.

## Buyer Request Stories

### US-007: Create Buyer Request

As a buyer, I want to create a product or service request, so that sellers can submit bids for what I need.

Priority: Must

Acceptance criteria:

- The buyer can enter request title and description.
- The buyer can select a category.
- The buyer can enter location and expected timeline.
- The buyer can optionally enter a budget range.
- The system validates required fields.
- The request becomes visible to eligible sellers after submission.

### US-008: Select Request Category

As a buyer, I want to choose a category for my request, so that the platform can match it with relevant sellers.

Priority: Must

Acceptance criteria:

- The buyer can view available parent categories.
- The buyer must select one category before submitting the request.
- The selected category is saved with the request.
- Sellers can later discover the request based on category matching.

### US-009: Add Optional Request Details

As a buyer, I want to add optional details such as budget, images, or attachments, so that sellers can understand my request better.

Priority: Could

Acceptance criteria:

- The buyer can add optional budget information.
- The buyer can add optional supporting information where supported.
- Optional details are visible to sellers who can access the request.
- The request can still be submitted without optional fields.

### US-010: Edit Request Before Bids

As a buyer, I want to edit my request before bids are received, so that I can correct mistakes or improve the request details.

Priority: Must

Acceptance criteria:

- The buyer can edit their own request before bids are submitted.
- The system saves updated request details.
- The buyer cannot edit another user's request.
- The system prevents invalid request data from being saved.

### US-011: Restrict Major Edits After Bids

As a seller, I want request details to stay reasonably stable after bids are submitted, so that my bid is based on reliable information.

Priority: Should

Acceptance criteria:

- The system detects when a request already has bids.
- Major request changes are restricted or clearly tracked.
- Sellers are not misled by untracked request changes.
- Admins can review request change history if needed.

### US-012: Close or Cancel Request

As a buyer, I want to close, cancel, or mark my request as fulfilled, so that request status accurately reflects the outcome.

Priority: Must

Acceptance criteria:

- The buyer can close or cancel their own open request.
- The buyer can mark an awarded request as fulfilled.
- Sellers can no longer submit bids to closed, cancelled, or fulfilled requests.
- Related bid statuses are updated when appropriate.

### US-013: View Request History

As a buyer, I want to view my request history, so that I can track current and past marketplace activity.

Priority: Must

Acceptance criteria:

- The buyer can view open requests.
- The buyer can view closed, awarded, fulfilled, or cancelled requests.
- The buyer can open a request to view details and bids.
- The buyer only sees their own private request history.

## Seller Profile and Discovery Stories

### US-014: Create Seller Profile

As a seller, I want to create a seller profile, so that buyers can understand who is bidding on their requests.

Priority: Must

Acceptance criteria:

- The seller can enter business or professional details.
- The seller can provide service location.
- The seller can select categories they serve.
- The seller can update their profile.
- The profile shows verification and rating information where available.

### US-015: Select Seller Categories

As a seller, I want to select the categories I serve, so that I only see relevant buyer requests.

Priority: Must

Acceptance criteria:

- The seller can view available categories.
- The seller can select one or more categories.
- The system saves seller category preferences.
- Matching requests use selected seller categories.

### US-016: View Matching Requests

As a seller, I want to view buyer requests that match my categories and location, so that I can find opportunities to bid.

Priority: Must

Acceptance criteria:

- The seller can see eligible open requests.
- Requests match seller categories.
- Requests can be filtered by category, location, status, or date where supported.
- Closed or fulfilled requests cannot be bid on.

### US-017: Search and Filter Requests

As a seller, I want to search and filter buyer requests, so that I can quickly find the most relevant opportunities.

Priority: Should

Acceptance criteria:

- The seller can filter requests by category.
- The seller can filter requests by location.
- The seller can filter requests by date or status.
- Search and filter results are clear and easy to scan.

## Bidding Stories

### US-018: Submit Bid

As a seller, I want to submit a bid on a buyer request, so that I can compete to win the work or sale.

Priority: Must

Acceptance criteria:

- The seller can submit a bid on an eligible open request.
- The bid includes price, message, availability, timeline, and terms.
- The system validates required bid fields.
- The buyer is able to view the submitted bid.
- The seller cannot bid on closed, cancelled, or fulfilled requests.

### US-019: Edit or Withdraw Bid

As a seller, I want to edit or withdraw my bid before it is accepted, so that I can correct mistakes or change my offer.

Priority: Should

Acceptance criteria:

- The seller can edit their own bid before acceptance.
- The seller can withdraw their own bid before acceptance.
- The buyer can see the latest valid bid state.
- Accepted bids cannot be edited or withdrawn without a future dispute or cancellation flow.

### US-020: Track Bid Status

As a seller, I want to track the status of my bids, so that I know whether they are submitted, shortlisted, accepted, rejected, withdrawn, or closed.

Priority: Must

Acceptance criteria:

- The seller can view submitted bids.
- Each bid shows its current status.
- Bid status updates when the buyer acts on the request.
- The seller can view bid history for their account.

### US-021: Enforce Free Seller Bid Limits

As a platform owner, I want free sellers to have bid limits, so that premium subscriptions have clear value.

Priority: Should

Acceptance criteria:

- The system can track seller bid usage.
- The system can limit free seller bids by a defined period.
- The seller is informed when they reach the limit.
- Premium sellers can receive higher limits.

## Bid Comparison and Selection Stories

### US-022: View Bids for Request

As a buyer, I want to view all bids submitted for my request, so that I can compare available offers.

Priority: Must

Acceptance criteria:

- The buyer can view bids for their own request.
- The buyer cannot view private bids for another buyer's request.
- Each bid shows key information needed for comparison.
- Bids are displayed clearly.

### US-023: Compare Bids

As a buyer, I want to compare bids by price, seller rating, location, message, timeline, and terms, so that I can choose the best offer.

Priority: Must

Acceptance criteria:

- Bid comparison shows price.
- Bid comparison shows seller name and rating.
- Bid comparison shows timeline and terms.
- Bid comparison helps the buyer make a decision without contacting every seller manually.

### US-024: Shortlist Bid

As a buyer, I want to shortlist bids, so that I can narrow my options before choosing a winner.

Priority: Should

Acceptance criteria:

- The buyer can mark a bid as shortlisted.
- The buyer can remove a bid from the shortlist.
- Shortlisted status is visible to the buyer.
- Shortlisting does not accept the bid automatically.

### US-025: Accept Winning Bid

As a buyer, I want to accept one winning bid, so that I can proceed with the seller I choose.

Priority: Must

Acceptance criteria:

- The buyer can accept one bid for their own request.
- The accepted bid status changes to accepted.
- The request status changes to awarded.
- Other bids are marked rejected or closed as appropriate.
- Sellers are notified where notifications are supported.

## Chat and Communication Stories

### US-026: Chat About a Request or Bid

As a buyer or seller, I want to chat inside the platform, so that we can clarify request details without leaving the marketplace.

Priority: Must

Acceptance criteria:

- Buyers and sellers can exchange messages related to a request or bid.
- Chat conversations are linked to the relevant request or bid.
- Users can only access conversations they are part of.
- Chat history is retained.

### US-027: Report Chat Message

As a user, I want to report suspicious or inappropriate chat messages, so that platform admins can review harmful behavior.

Priority: Should

Acceptance criteria:

- The user can report a chat message.
- The report includes the relevant message and conversation.
- Admins can review reported messages.
- Reported messages remain available for moderation.

### US-028: Review Reported Chat

As an admin, I want to review reported chat messages, so that I can protect users from misuse or fraud.

Priority: Should

Acceptance criteria:

- The admin can view reported chat messages.
- The admin can view related request, bid, and user context.
- The admin can take moderation action where needed.
- The system records admin moderation action.

## Ratings and Feedback Stories

### US-029: Buyer Rates Seller

As a buyer, I want to rate a seller after completion, so that future buyers can make better decisions.

Priority: Must

Acceptance criteria:

- The buyer can rate the seller after an accepted or completed marketplace interaction.
- The rating is linked to the relevant request or bid.
- The rating contributes to the seller rating summary.
- The buyer cannot leave unlimited duplicate ratings for the same interaction.

### US-030: Seller Gives Buyer Feedback

As a seller, I want to provide feedback about a buyer, so that the platform can build trust on both sides of the marketplace.

Priority: Should

Acceptance criteria:

- The seller can leave feedback after a completed interaction.
- Feedback is linked to the relevant request or bid.
- Feedback is visible according to platform rules.
- Feedback can be reported if inappropriate.

### US-031: Report Feedback

As a user, I want to report misleading or inappropriate feedback, so that unfair ratings can be reviewed.

Priority: Should

Acceptance criteria:

- The user can report feedback.
- Admins can review reported feedback.
- Admins can take moderation action.
- Moderation action is recorded.

## Subscription and Premium Seller Stories

### US-032: View Seller Subscription Status

As a seller, I want to view my subscription status, so that I know whether I am using the free or premium plan.

Priority: Must

Acceptance criteria:

- The seller can see current subscription status.
- The system distinguishes free and premium seller accounts.
- Premium features are only available to eligible sellers.
- Admins can view seller subscription status.

### US-033: Access Premium Bid Limits

As a premium seller, I want higher bid limits, so that I can compete for more buyer requests.

Priority: Should

Acceptance criteria:

- The system identifies premium seller accounts.
- Premium sellers receive higher bid limits than free sellers.
- The seller can see remaining bid allowance where supported.
- Free sellers are encouraged to upgrade when limits are reached.

### US-034: View Market Insights

As a premium seller, I want to view market insights, so that I can price my bids more competitively.

Priority: Should

Acceptance criteria:

- Premium sellers can view available market insights.
- Insights may include competitor bid ranges or average bid prices.
- Insights avoid exposing unnecessary personal or sensitive data.
- Insights are only shown when enough data exists to be meaningful.

### US-035: Start Premium Trial

As a seller, I want to try premium features for a limited time, so that I can decide whether the subscription is valuable.

Priority: Could

Acceptance criteria:

- The system can represent premium trial status.
- Trial users can access selected premium features.
- The seller can see trial status and end date.
- The system can return the seller to free status after trial expiration.

## Trust, Safety, and Moderation Stories

### US-036: Report Suspicious User or Activity

As a user, I want to report suspicious accounts, requests, bids, messages, or feedback, so that the platform can investigate misuse.

Priority: Must

Acceptance criteria:

- The user can submit a report.
- The report identifies the related user or content.
- Admins can view submitted reports.
- The reporting user receives confirmation that the report was submitted.

### US-037: Review User Reports

As an admin, I want to review user reports, so that I can identify fraud, spam, or policy violations.

Priority: Must

Acceptance criteria:

- The admin can view reports.
- The admin can see related users and marketplace activity.
- The admin can update report status.
- The system records admin action.

### US-038: Restrict or Suspend Account

As an admin, I want to restrict or suspend suspicious accounts, so that I can protect the marketplace.

Priority: Must

Acceptance criteria:

- The admin can change user status.
- Restricted users have limited access.
- Suspended users cannot use marketplace features.
- The system records the moderation action and reason.

### US-039: Flag Suspicious Behavior

As an admin, I want the system to flag suspicious behavior, so that I can review potential fraud earlier.

Priority: Should

Acceptance criteria:

- The system can flag repeated account creation patterns.
- The system can flag spam bidding behavior.
- The system can flag unusual verified contact changes.
- Admins can review flagged records.

## Admin Operation Stories

### US-040: View Users

As an admin, I want to view users, so that I can manage buyers, sellers, and suspicious accounts.

Priority: Must

Acceptance criteria:

- The admin can view user records.
- The admin can distinguish buyers, sellers, premium sellers, and admins.
- The admin can view account status and verification status.
- The admin can search or filter users where supported.

### US-041: View Requests and Bids

As an admin, I want to view buyer requests and seller bids, so that I can monitor marketplace activity.

Priority: Must

Acceptance criteria:

- The admin can view request records.
- The admin can view bid records.
- The admin can see statuses and related users.
- The admin can search or filter records where supported.

### US-042: Manage Categories

As an admin, I want to manage product and service categories, so that marketplace matching stays organized.

Priority: Should

Acceptance criteria:

- The admin can create categories.
- The admin can update categories.
- The admin can activate or deactivate categories.
- Category changes are reflected in buyer request creation and seller profile setup.

### US-043: View Platform Metrics

As an admin or platform owner, I want to view marketplace metrics, so that I can understand platform health and growth.

Priority: Should

Acceptance criteria:

- The system tracks registered buyers.
- The system tracks registered sellers.
- The system tracks request volume.
- The system tracks bid volume.
- The system tracks activity by category and location.

## Notification Stories

### US-044: Notify Buyer of New Bid

As a buyer, I want to be notified when a seller submits a bid, so that I can review offers quickly.

Priority: Should

Acceptance criteria:

- The buyer receives an in-app notification when a new bid is submitted.
- The notification links to the relevant request or bid.
- The notification is only sent to the request owner.

### US-045: Notify Seller of Relevant Request

As a seller, I want to be notified when a relevant buyer request is created, so that I can submit a bid quickly.

Priority: Should

Acceptance criteria:

- The seller receives an in-app notification for relevant requests.
- Relevance is based on category and, where supported, location.
- The notification links to the request.

### US-046: Notify User of Chat Message

As a buyer or seller, I want to be notified when I receive a chat message, so that I can respond promptly.

Priority: Should

Acceptance criteria:

- The user receives an in-app notification for new chat messages.
- The notification links to the chat conversation.
- Users do not receive notifications for conversations they are not part of.

### US-047: Notify Seller of Bid Outcome

As a seller, I want to be notified when my bid is accepted, rejected, or closed, so that I know the outcome.

Priority: Should

Acceptance criteria:

- The seller receives a notification when their bid is accepted.
- The seller receives a notification when their bid is rejected or closed.
- The notification links to the relevant bid or request.

## Future User Stories

### US-048: Buyer Request Limits

As a platform owner, I want to limit free buyer requests in the future, so that buyer-side monetization can be introduced carefully.

Priority: Future

Acceptance criteria:

- The system can track buyer request usage.
- The system can apply monthly free request limits.
- Buyers can be prompted to upgrade or purchase more request capacity.

### US-049: Paid Request Boost

As a buyer, I want to boost a request, so that sellers are more likely to see and respond quickly.

Priority: Future

Acceptance criteria:

- The buyer can choose to boost an eligible request.
- Boosted requests receive improved visibility.
- Boost status and duration are visible.
- Payment or billing is handled through a future monetization flow.

### US-050: Payment Processing

As a platform owner, I want to support payment processing, so that seller subscriptions and future buyer payments can be handled inside the platform.

Priority: Future

Acceptance criteria:

- The system can integrate with a payment provider.
- The system can process seller subscription payments.
- Payment status updates subscription status.
- Payment events are recorded for support and audit.

### US-051: Subcategories

As a buyer or seller, I want more specific subcategories, so that requests and bids can be matched more accurately.

Priority: Future

Acceptance criteria:

- Admins can manage subcategories.
- Buyers can select subcategories when creating requests.
- Sellers can select subcategories they serve.
- Search, filtering, and reporting can use subcategories.

### US-052: Advanced Fraud Detection

As an admin, I want automated fraud detection, so that suspicious marketplace activity can be identified faster.

Priority: Future

Acceptance criteria:

- The system can detect suspicious account patterns.
- The system can detect unusual bidding behavior.
- The system can detect repeated policy violations.
- Admins can review and act on fraud alerts.

## Open Questions

- Should marketplace trust verification require email verification, mobile verification, or both?
- How many free bids should a free seller receive each month?
- Should premium sellers receive a free trial at launch?
- Should chat be available before a seller submits a bid, after a bid is submitted, or only after buyer shortlisting?
- Which category and location should be used for the first pilot launch?
- Should one account be allowed to act as both buyer and seller?
- When should buyer request limits or buyer subscriptions be introduced?
