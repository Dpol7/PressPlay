# PressPlay — Commitment-based Movie Picker

PressPlay is a movie decision app for people who struggle to pick what to watch.

## Core idea

Users pay a small commitment amount up front (example: `$6`).
The app picks a movie and sends the users to a deep link where they can rent/buy it.

- If they **follow through** (verified by proof of purchase), they receive a partial refund (example: `$5`).
- PressPlay keeps a fixed **Decision Fee** (example: `$1`).
- If they **do not follow through** within a deadline, PressPlay keeps the full commitment amount.

This creates a financial nudge that helps users stop overthinking and actually start watching.

## User flow (MVP)

1. **Create session**
   - User signs in and chooses preferences (streaming services, genres, runtime, content rating).
   - Optional: invite partner/friend for shared decision mode.

2. **Stake commitment**
   - User authorizes a payment of `$6`.
   - Funds are held in app wallet / payment processor balance.

3. **Movie lock-in**
   - Recommender selects one title from available provider catalog.
   - App displays: “Locked pick: _Movie Title_” with countdown (e.g., 6 hours).

4. **Deep link to purchase**
   - App redirects user to provider purchase/rent page.
   - Example deep links can target Apple TV, Amazon Prime Video, YouTube Movies, etc.

5. **Proof verification**
   - Preferred: provider API/webhook verification (if partner access exists).
   - Fallback (MVP): receipt upload + OCR + manual or automated validation.

6. **Settlement**
   - Verified purchase before deadline: refund `$5`, keep `$1` fee.
   - Not verified in time: keep full `$6`.

## Architecture blueprint

### Frontend
- Mobile-first web app (Next.js or React Native).
- Screens:
  - Onboarding + payment method
  - Preference setup
  - Locked movie reveal
  - Verification status + refund status

### Backend
- API service (Node.js/TypeScript recommended for MVP).
- Components:
  - Recommendation service (TMDB metadata + provider availability)
  - Session state machine (`created -> funded -> locked -> verified|expired -> settled`)
  - Payment orchestration
  - Verification pipeline

### Data model (minimal)
- `users`
- `watch_sessions`
- `session_participants`
- `movie_candidates`
- `payments`
- `verifications`
- `settlements`

## Payment and compliance notes

Because this includes taking/returning money conditionally, treat this as **fintech-adjacent**:

- Use a licensed payment processor that supports holds, captures, and refunds.
- Keep funds flow transparent in Terms of Service.
- Clearly define what counts as valid proof and dispute process.
- Validate gambling-sweepstakes boundaries by jurisdiction.
- Implement anti-fraud controls (duplicate receipts, edited screenshots, replayed transactions).

## Verification options (practical)

1. **Best UX / hardest integration**: direct provider API confirmation.
2. **Middle**: email receipt parsing integration.
3. **Fast MVP**: screenshot upload + OCR + confidence threshold + human review queue.

## Suggested MVP policy

- Commitment: `$6`
- Decision Fee: `$1`
- Verification window: `6 hours`
- Auto-refund once verified: immediate
- One dispute appeal allowed within 24 hours

## Metrics to track

- `% sessions completed`
- `% verified purchases`
- Average decision-to-purchase time
- Refund success rate and latency
- Fraud/chargeback rate
- Repeat weekly users

## 2-week MVP build plan

### Week 1
- Auth + payments setup
- Movie catalog + provider filtering
- Lock-in session state machine
- Basic deep-link routing

### Week 2
- Receipt upload verification
- Settlement automation
- Admin dispute dashboard
- Analytics events and funnel

## Example API endpoints

- `POST /sessions` — create decision session
- `POST /sessions/:id/fund` — charge commitment
- `POST /sessions/:id/lock` — lock selected movie
- `GET /sessions/:id/deeplink` — get purchase URL
- `POST /sessions/:id/verify` — submit receipt/proof
- `POST /sessions/:id/settle` — trigger payout logic

## Risks and mitigation

- **Provider purchase verification availability**
  - Mitigation: launch with receipt verification path first.
- **User trust around “kept funds”**
  - Mitigation: clear timer, transparent rules, in-app reminders.
- **Chargebacks**
  - Mitigation: strong evidence logs + explicit consent screen.

## Next step recommendation

Start with a “manual verification concierge beta” for 50–100 users before automating APIs.
This validates willingness-to-pay and completion behavior before deeper provider integrations.
