# WanderSplit

A mobile app to track group trip expenses and settle up fairly — with adjustable share %, multi-currency, receipt photos, and (later) AI receipt parsing.

## Tech

- Mobile: React Native (Expo, TypeScript)
- Backend: Node.js, TypeScript, Express
- DB/Storage/Auth: Supabase

## Run locally

- Frontend: Expo Go on your phone
- Backend: Node/Express on your computer

## Project layout

wandersplit/
apps/
mobile/ # Expo app
server/ # Express API

## Roadmap (high level)

1. Scaffolding
2. Backend API skeleton
3. Mobile skeleton ↔ API ping
4. DB schema (accounts, groups, members, expenses)
5. Auth + join/invite flows
6. Expense CRUD + images
7. Settlement algorithm (supports custom % weights)
8. Multi-currency conversion
9. Finish flow + transparency view
10. Deploy backend (free tier) + polish
11. Bonus: AI receipt parsing
