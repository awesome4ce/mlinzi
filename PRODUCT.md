# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

The primary audience is the GENE 225 teaching team and class panel at Stanford (Fall 2026), who grade the project at the Week 10 presentations alongside a written paper. They need to grasp the business model and believe the product is real within a few minutes.

The product it depicts serves affluent Kenyans, starting in Nairobi, who pay for proactive health oversight. Secondary users inside the product are Moyo's licensed Kenyan nurses (working a flag queue on shift), partner-hospital doctors (receiving escalations), and private insurers such as Jubilee Health (viewing pooled cohort data and opted-in members).

## Product Purpose

Moyo (Swahili for "heart") is a startup concept: a proprietary health wearable plus a remote care service. The band measures; an AI flags anomalies around the clock; a licensed Kenyan nurse calls the member; a doctor at a partner hospital in Nairobi handles escalation.

The website is a clickable product demo, not a marketing site. Success means the panel watches one scenario play out and understands, without extra explanation, who sees what at each step: member, nurse, doctor, insurer.

## Positioning

Other wearables give people numbers. Moyo gives them a Kenyan nurse and doctor who act on those numbers; the band is the entry ticket to the care team. Owning the device keeps the data rights (no HealthKit sharing limits), and insurers' group-risk models trained on Moyo data create switching costs.

## Operating Context

- Presented live at Week 10: one presenter clicks through on a projector while talking, so the demo must read from the back of a room and run on cue.
- Deployed at https://moyo-care.vercel.app from the `awesome4ce/mlinzi` repo; Ethan Seung and Steven Diaz both edit it.
- Submitted alongside a written paper that reuses the competitive analysis.

## Capabilities and Constraints

- Single static `index.html` (HTML, CSS, vanilla JS), no build step, deployed by Vercel on push to `main`.
- Live scenarios are binding: rising blood pressure, irregular heart rhythm, and poor sleep/stress. Running one updates the member app, the care team console, and the insurer view together. The BP scenario starts from a rise in resting heart rate; the nurse asks for a home-cuff reading, which the demo takes automatically before the nurse acts.
- The band tracks heart rhythm, resting heart rate, HRV, SpO2, sleep and skin temperature (per the final paper). It does not measure blood pressure or diagnose; rhythm detection is licensed from a certified vendor and doctors make every diagnosis.
- Insurers see group-level, de-identified data. Members may opt in to individual sharing, used only for faster care approval, never to raise an individual's premium or deny cover (Kenya Data Protection Act 2019 treats health data as sensitive).
- Pricing (from the final paper): Consumer KES 30,000/year (about KES 2,500/month), wearable, monitoring, nurse calls, doctor referrals and courier shipping included. Insurer bundle KES 1,800/member/month wholesale inside top-tier plans. Costs: KES 7,800 per band plus about KES 673/member/month.
- Expansion path: Kenya first, then other African markets, then a cheaper middle-class tier as data lowers costs.
- Not binding: the current four-tab structure, the shield logo, and the current visual style.

## Brand Commitments

- Name: Moyo, meaning "heart" in Swahili.
- Moyo presents as a tech product: dark, sleek, modern, and data-forward, with its own identity rather than borrowed from any one company. The user rejected the paper/notebook metaphor ("this is supposed to be a tech, not a notebook entry app"); do not bring back paper, handwriting, or stamp metaphors.
- Single dark theme only.

## Evidence on Hand

- No real users, pilot data, testimonials, partners, or clinical results exist. All people, readings, and pilot figures are fictional and must stay labelled as illustrative.
- Jubilee Health, Britam, Apple Watch, Oura, Whoop, Xiaomi, Huawei, Discovery Vitality, and Withings are real companies named only for comparison or as hypothetical partners; do not imply endorsement or partnership.
- Competitor details in the comparison table must be checked before the paper is published.
- Validation in the paper relies on comparables (Discovery Vitality, Oura/Whoop, concierge medicine) plus a designed 6-month pilot of about 100 users with one partner hospital.

## Product Principles

1. Show the care, not the gadget. Human follow-up is the product; sensor numbers are supporting evidence.
2. Every flag has an owner. Each scenario step names who acts (AI, member, nurse, doctor, insurer) and what they see.
3. Privacy is visible. Where insurer data appears, the limit on its use appears next to it.
4. Never overclaim. Illustrative data is labelled, and the band never diagnoses.
5. Legible at a distance. Anything shown during the live demo must read on a classroom projector.
