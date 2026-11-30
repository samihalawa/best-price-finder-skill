---
name: best-price-finder-skill
description: Find the lowest verified price or best deal for products, services, travel, meals, subscriptions or bulk purchases. Use for price comparisons, precios, ofertas, cheapest options, discount and coupon checks, Black Friday, current stock, shipped totals, seller quotes, or authorized calls to check price, availability or exact specifications. Rank eligible options by what the buyer will actually pay.
---

# Best Price Finder

Find the lowest verified cost that meets the user's requirements. For requests to find, compare, or verify prices, research and report. Placing an order, sending a quote request, contacting a seller, or changing a subscription requires separate authorization for that action.

## 1. Define an equivalent purchase

- Resolve the exact need, destination or pickup area, deadline, quantity, acceptable condition, hard compatibility and service requirements, budget, and seller or invoice constraints. Use prior context for the user's settled preferences and state consequential assumptions. Keep a strict condition such as new-only, a specific platform, or no drilling throughout the search. Check available prior evidence for model numbers, installed hardware, previous offers, paid receipts, or corrected scope when it can change the answer.
- Find the exact model and all usable identifiers such as SKU, EAN, MPN or ASIN. A condition, capacity, version, color, region, account, market, bundle, billing term, seller or fulfillment method can change the price or fit. For physical or visual questions, use Supercontext's visual search to locate and verify the user's photos, screenshots or manuals. A family name, ambiguous picture or generic ecosystem feature does not establish exact compatibility.
- For an equivalent-experience request, require the same functions, terms, support and practical access. Include lower-cost substitutions and trade-offs in a separate section when scope allows. If the requirement can be solved in a different way, compare complete solutions and recurring effort before recommending a merely cheaper item. Evaluate reuse only if permitted and the user actually has compatible equipment.

## 2. Search broadly before narrowing

- Search by exact identifiers and the job the item needs to do, using local language, alternative terminology, replacement parts or kits, nearby areas and category synonyms. Check manufacturer and distributor stores, multiple retailers, local specialists, authorized resellers, and appropriate comparison engines or marketplaces. Search packs, quantity tiers, different fulfillment options and mix-and-match bundles. Include refurbished, open-box or used offers only if acceptable. Consider ordinary non-promotional prices alongside sale claims.
- Search in batches. Expand when a result reveals a new seller, model, competing product family or price mechanism. For an explicit count, track candidates found, duplicates, hard rejections, and fully checked rows. Fill the requested number and grouping within the accessible market, or report exactly how many meet the standard and what remains. Keep distinct eligible seller offers even if their model is identical. Deduplicate aliases, mirrored listings, duplicate offers, and multiple marketplace URLs for the same seller, variant and fulfillment.
- Aggregators, snippets, coupon pages, generic marketplace “from” prices, and prior reports are leads. Follow them to the live seller or quote. If one source fails, retain what it did establish and use a supported route such as the retailer's product page, official app, different seller listing, or direct public documentation. Label unavailable material. Do not equate no results from one route with an empty market.

## 3. Verify the offer the buyer can use

1. Open the exact offer and select the correct variant, condition, configuration, seller, fulfillment, dates and quantity. Check stock for the whole order, destination-specific delivery or pickup, expiry, warranty and returns when they affect the decision. For local or time-limited offers, check the exact branch, hours or slot, party size and menu exclusions or minimum order.
2. Where available, open or assemble a reversible cart for the full quantity, stop before purchase, and check destination and terms without exposing the buyer's data. Record any account or location assumptions. If the cart and listing disagree, use the cart for what the buyer would pay and explain the discrepancy. A cart for one unit does not establish availability, shipping, or price for the full batch. When a cart change is out of scope or checkout is gated, use visible evidence and label the missing layer.
3. Inspect the actual selected offer or visible capture. Distinguish a direct price, a shared variant selector, a condition-specific offer list, a derived market statistic, and a loading or error page. A shared product URL or cover image can legitimately support multiple conditions when the selected option is shown. Watch for mismatched screenshots, wrong storage or grade, zero placeholders, monthly installments presented as purchase prices, trade-in credits, accessory-only listings, deposits, prices that exclude mandatory charges, and offers that match a label but lack the required function.
4. Verify promotions at the seller and cart where possible. Record the normal-price reference and its evidence, eligibility, code, expiry, minimum spend, participating items, and stacking. Check whether comparable non-sale offers are cheaper. If a credible baseline is absent, give the verified payable price without validating the advertised savings. Keep cash back, gifts, credits and conditional discounts visible but outside the immediate payable total unless already applied.
5. For closed-price replies, read the full provider response, exact scope and exclusions, dates, currency, VAT treatment and validity. Separate firm quotes, estimates or ranges, requests for information, declines, and irrelevant replies. Normalize scope and regions before ranking. Use the existing supplier quote workflow for authorized outreach, and verify native sends and compare actual replies before claiming coverage.
6. For subscriptions or negotiated account offers, check the authorized account or provider quote, contract term, renewal, billing cadence, fees, minimum seats, and equivalent service. Compare total over the same period and show one-time and recurring costs. A public entry price or payment method listed in code does not establish the offer visible to that account or channel.

### Call sellers when the buyer asks

1. Follow the scope of the authorization. For “call if the site doesn't say,” check the official offer first and call about the missing facts. For “call them all,” enumerate the authorized sellers, deduplicate destinations, match the exact branches and phone numbers to official listings, and check local opening hours. Use prior calls and transcripts to recover proven setup and outstanding questions. If asked to make the calls yourself, use your own supported provider tools or API. Another agent's session can show how the workflow worked.
2. Verify the funded Telnyx account, active TeXML connection, authorized outbound caller ID and destination permissions. Reuse an existing authenticated connector when available. Otherwise, use the Telnyx API with `TELNYX_API_KEY` from the existing authorized environment or credential store. Resolve `TELNYX_TEXML_APP_ID`, `TELNYX_ASSISTANT_ID`, and `TELNYX_FROM_NUMBER` from verified account records. Use a task-specific Telnyx Voice AI assistant and read back its effective configuration before dialing. Keep live account identifiers and secret values out of the skill and tool output. Match active and recent calls to the exact destination and enquiry before placing or retrying a call.
3. Configure the assistant's `greeting` with a brief identification and the first product question in the seller's language. For outbound enquiries, a short spoken opening when the line connects avoids long silence while each side waits for the other. In the instructions, make clear that the greeting already contains the first question. Ask one question at a time, wait through a transfer or stock check, and handle voicemail according to the agreed scope. Use supported answering-machine detection when available, and leave a message only if authorized. Use a natural local-language voice, allow a polite hangup, and follow any recording or disclosure requirements that apply. Limit the enquiry to verified facts and requested questions. Do not invent personal details, make commitments, reserve stock or place orders.
4. Ask the decisive question first, then confirm the exact item or specification, quantity, store stock or ability to order, the complete price with tax and required extras, promotion eligibility and expiry, and pickup or delivery timing as applicable. A visually similar variant, coating or tint may serve a different purpose. For example, with prescription lenses ask whether a colored lens has a specified transmission curve or cutoff wavelength, and ask about UV protection and polarization separately for sunglasses. If the seller needs a prescription, measurement or visit for a quote, record that dependency. Do not convert a general “yes” into exact compatibility, a firm quote, or on-hand stock.
5. Launch through the verified connector operation for a TeXML AI call, or use the inline API route below. Use named destinations only, normally one active enquiry at a time. On a timeout or ambiguous result, reconcile active calls, call events and recent conversations before resending. If a call ends without the answer, check for no answer, voicemail, IVR, an early disconnect or a delayed greeting. Retry when there is a materially better time or a fix to the call setup and the buyer's scope permits it. Stop after a refusal or a request not to call again.

Inspect the active calls and reconcile any matching enquiry before running the separate dial command.

```bash
: "${TELNYX_API_KEY:?}" "${TELNYX_TEXML_APP_ID:?}"
telnyx_api='https://api.telnyx.com/v2'
curl --silent --show-error --fail-with-body --max-time 15 \
  -H "Authorization: Bearer $TELNYX_API_KEY" \
  "$telnyx_api/connections/$TELNYX_TEXML_APP_ID/active_calls"
```

When the preflight is complete, run the following command once for the verified destination.

```bash
: "${TELNYX_API_KEY:?}" "${TELNYX_TEXML_APP_ID:?}" "${TELNYX_ASSISTANT_ID:?}"
: "${TELNYX_FROM_NUMBER:?}" "${TELNYX_TO_NUMBER:?}"
telnyx_api='https://api.telnyx.com/v2'
jq -n --arg from "$TELNYX_FROM_NUMBER" --arg to "$TELNYX_TO_NUMBER" \
  --arg assistant "$TELNYX_ASSISTANT_ID" \
  '{From:$from,To:$to,AIAssistantId:$assistant,Timeout:32,TimeLimit:150}' |
  curl --silent --show-error --fail-with-body --max-time 15 \
    -H "Authorization: Bearer $TELNYX_API_KEY" \
    -H 'Content-Type: application/json' --data-binary @- \
    "$telnyx_api/texml/ai_calls/$TELNYX_TEXML_APP_ID"
```

6. Wait for the call to end and verify it directly with Telnyx. Use `GET /v2/call_events` or the supported call-status operation for ring, answer and hangup events. Use `GET /v2/ai/conversations` to match the destination, timestamp, assistant and call identifier, then `GET /v2/ai/conversations/{conversation_id}/messages` for the transcript. Read the exchange in spoken order. A queued response only proves dispatch, an answered event can be a machine, and the assistant's words do not establish an answer from the seller. When a transcript ends mid-question, contains ambiguous speech or conflicts with events, check the available primary evidence and report only what is clear. Summarize each branch, the result, the price certainty, and any missing detail. Retain the native conversation or call reference for verification.

See the [Telnyx outbound AI call reference](https://github.com/team-telnyx/knowledge-base/blob/main/wiki/dev-docs/telnyx-ai-assistants--part-1.md#outbound-calls-via-api) and [Telnyx HTTP API specification](https://github.com/team-telnyx/openapi) for the current request fields and endpoint shapes.

## 4. Calculate and classify the evidence

- For the chosen quantity, sum line-item totals, required accessories or shared hardware, shipping, installation, mandatory fees, applicable tax that is not already included, and confirmed immediate discounts. Do not count checkout components twice. Show the effective unit cost from the complete basket and split mixed baskets by seller. If some prices are ex-tax, show gross and net when useful and only credit recoverable tax when established. For foreign currency, cite the dated conversion and known conversion charges. For recurring purchases, calculate the relevant total over the same horizon.
- Keep acquisition, recurring and switching costs traceable. Report estimates, optional services, returnable deposits, trade-ins and later rebates separately. Where shipping, stock, add-ons or tax are unresolved, report a subtotal or interval and name the missing cost. A search result, live listing, cart at destination, valid supplier quote, paid order and supplier invoice represent different evidence. A proforma is a quote or estimate.
- For secondhand markets, keep asking prices and completed sales distinct. If a market estimate is requested, deduplicate sellers and listings, define any accepted sample and filters, show sample size and geography, and disclose weighting or omitted platforms. Recalculate the arithmetic and verify the inputs independently. An accurate median or weighted total can still rest on the wrong condition or unsupported sources.

## 5. Give a recommendation the user can act on

Lead with the **cheapest verified option that meets the important requirements** and its total. Include a runner-up if meaningfully different. If every cheap option fails a hard requirement, name that requirement and report the cheapest verified qualifying alternative, or give the strongest provisional lead with the missing proof.

For each actionable offer show seller, exact item or scope, condition, amount and currency, quantity, tax and delivery status, relevant limits, date checked, and a direct link or exact quote reference. A compact table works well. Separate exact fits, conditional lower-cost options, and excluded price traps when the distinction affects the decision. Verify decisive winner and runner-up offers again before delivering, and make any incomplete coverage or remaining compatibility check explicit.
