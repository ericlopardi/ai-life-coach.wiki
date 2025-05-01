## Stripe Integration Overview

### Stripe API Features Needed:

#### Customers (`/v1/customers`)
| Action      | Purpose                                |
|-------------|-----------------------------------------|
| **Create**  | When user signs up or begins checkout   |
| **Retrieve**| Get customer metadata or status         |
| **Update**  | Add metadata (e.g., Firebase UID)       |
| **Delete**  | (Optional) Remove inactive test users   |
| **List All**| Admin-only analytics                    |
| **Search**  | Find customer by email or metadata      |

---

#### Checkout Sessions (`/v1/checkout/sessions`)
| Action      | Purpose                                       |
|-------------|-----------------------------------------------|
| **Create**  | Start the Pro subscription signup             |
| **Retrieve**| Check session status or linked subscription   |
| **Expire**  | Invalidate unused sessions                    |
| **List All**| (Optional) Admin or debug purposes            |
| **Update**  | Limited — rarely used in subscription flows   |

---

#### Subscriptions (`/v1/subscriptions`)
| Action      | Purpose                                         |
|-------------|-------------------------------------------------|
| **Create**  | Stripe handles this via Checkout (optional here)|
| **Retrieve**| Check user’s subscription status or renewal     |
| **Update**  | Upgrade/downgrade plans                         |
| **Cancel**  | Allow user to stop recurring billing            |
| **Resume**  | Restart subscription if canceled recently       |
| **List All**| Admin-only listing                              |
| **Search**  | Lookup by customer ID                           |

---

## Stripe Checkout Flow (Frontend)

- **Expo SDK Used:** `@stripe/stripe-react-native`
- **User Action:** Click "Upgrade to Pro"
- **App Flow:**
  1. App calls backend `/api/stripe/create-checkout-session`
  2. Backend creates Stripe Checkout Session
  3. Frontend opens session URL in WebView
  4. Stripe handles payment + subscription
  5. Webhook confirms Pro status and updates DB

---

## Webhook Strategy

**Webhook Endpoint:** `POST /api/stripe/webhook`

**Events to Handle:**
- `checkout.session.completed` → Mark user as "pro"
- `invoice.paid` → Confirm subscription is active
- `customer.subscription.updated` → React to renewals, pauses, etc.
- `customer.subscription.deleted` → Revoke "pro" status

**Data Mapping:**
- Match webhook `customer` → your `users.stripeCustomerId`
- Update:
  - `subscriptionType: "pro"` / `"free"`
  - `subscriptionStatus: "active" | "canceled" | "past_due"`
  - `stripeSubscriptionId`

---

## Pro User Validation (Backend)

When a user hits a premium endpoint:
- Validate Firebase ID token
- Query MongoDB for user record
- Check:
  ```js
  user.subscriptionType === 'pro' &&
  user.subscriptionStatus === 'active'