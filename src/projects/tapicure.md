---
title: "tapicure"
tagline: "Your business card, on your nail. A tiny chip sealed inside a BIAB manicure: someone taps your nail with their phone and your Instagram, booking page or website opens. Opening soon."
description: "tapicure — a tiny NFC chip sealed inside a BIAB manicure. Tap the nail with a phone and your Instagram, booking page or website opens; change the link any time. Opening soon."
status: "soon"
prompt: "$ ./tapicure --tap"
schemaType: "WebSite"
websiteUrl: "https://www.tapicure.com"
tags: ["nfc", "typescript", "cloudflare workers", "d1", "stripe", "no framework"]
links:
  - label: "tapicure.com →"
    href: "https://www.tapicure.com"
    primary: true
---

## What it is

Your business card, on your nail. A tiny chip sits inside a BIAB manicure, sealed in like nail art, with no battery. Someone taps your nail with their phone and your Instagram, booking page or website opens. Each chip points to a short Tapicure address, so you can change where it goes from your phone at any time, and the chip stays where it is.

It's for the people wearing it, and for nail technicians who want to offer it in the chair. Ordering isn't open yet: see [tapicure.com](https://www.tapicure.com).

## Why it exists

First and foremost because it's cool, and fun, and why not?

Second, so it can be a case study for [Golden Record Consulting](https://goldenrecordconsulting.com): as a subscription business, it can show what a best-in-class financial data setup looks like for a small and (hopefully) growing company.

## How it's built

A small Cloudflare Worker in TypeScript, a static site with no framework, and a D1 database kept in the EU. Payments go through Stripe. The chip itself only holds a short link; everything else lives behind it, which is why the destination can change mid-manicure.
