# Akkd

One link or QR code that gives a small shop its menu, orders and bookings, in Arabic and English.

**Try it: [akkd.app](https://akkd.app/en).** Open any demo shop and order or book like a customer. Nothing is sent.

<p>
  <img src="assets/akkd-home.png" width="30%" alt="Akkd start page with two choices, orders or bookings">
  <img src="assets/akkd-orders.png" width="32.5%" alt="A demo menu for a burger shop on a phone">
  <img src="assets/akkd-bookings.png" width="32.5%" alt="A demo booking page for a beauty centre with free times">
</p>

## The problem

A small shop often takes orders by chat and bookings by phone. Items get missed, two people ask for the same time, and a price change means printing the menu again.

## My part

I was the product owner, from the idea to the first full release in November 2026. AI coding agents wrote the code under my direction. For the last two weeks before the release they worked through [Autopilot](https://github.com/amg15490/autopilot).

It is a side project I learned from.

## Decisions I made

| Decision | Why |
|---|---|
| Two doors: orders or bookings | A barber and a burger shop need different things, so the first question is which one you are |
| A look for each trade | A clinic should not look like a restaurant. There are 20 demo shops to try |
| The shop edits everything itself | Prices, places and hours change. The owner should not have to ask me |
| The customer pays the shop directly | InstaPay or mobile wallet, with no commission on orders |
| One time, one customer | Once a time is booked, it closes for everyone else |

## How it is built

Next.js, React, TypeScript, Supabase (PostgreSQL) and Vercel.

Every change had to pass a type check, the tests in two time zones, a full build, the rules that keep one shop from seeing another shop's data, and a scan for leaked keys.

## What I learned

I put too much into the first version. Next time I would finish one trade, put it in front of real shops, and add the rest after.

---

The code is private. This page is about the product and the decisions behind it. Photo credits are at [akkd.app/credits](https://akkd.app/credits).
