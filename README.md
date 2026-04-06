# The Identity Gap — Woolworths SA

**A customer experience audit by Ventura Decision Systems**

Live demo: [your-url-here]

---

## What this is

An independent audit of a broken customer journey on the Woolworths South Africa online platform — and a working prototype of the fix.

In-store loyalty members (WRewards / MyDifference) who attempt to shop online for the first time hit a circular dead end with no exit:

1. Sign in fails — email not found on e-commerce auth system
2. Forgot password fails — no e-commerce account exists to reset
3. New account blocked — SA ID already linked to loyalty profile
4. Sign-in link from that error loops back to step 1

The loyalty data exists. The system even surfaces the correct email during the "ID already registered" error. The problem is a missing bridge between the in-store identity layer and the e-commerce authentication system.

---

## What's in the demo

- **Interactive prototype** — walk through the broken experience step by step, then switch to the proposed "Claim Your Account" fix flow
- **Business impact stats** — research-backed figures on what login friction costs retailers at scale
- **Revenue impact calculator** — adjust traffic, AOV, loyalty mix, and conversion rate to model the revenue leak in rands

---

## The fix

A "Claim Your Account" bridge flow that resolves the issue in 3 implementation steps:

1. One conditional — when e-commerce auth returns "not found", surface the claim path CTA
2. One API call — query the loyalty/POS system via a shared identifier (rewards card or SA ID)
3. One write — provision an e-commerce account and attach the loyalty profile ID as a foreign key

No new data collection. No infrastructure rebuild. The identifiers required already exist in the loyalty database.

---

## About

**Ventura Decision Systems** is a digital experience consultancy specialising in loyalty and e-commerce identity unification for South African retailers.

**Sabelo Thwala**, Founder  
Pretoria, South Africa

---

*This audit documents a real customer experience failure discovered through direct use of the Woolworths platform. All research references are cited within the demo. This work is produced independently and is not affiliated with Woolworths Holdings Limited.*
