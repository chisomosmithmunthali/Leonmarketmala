# LeonMarketMala marketplace starter

Responsive React/Vite frontend starter for Malawi: search and categories, Supabase authentication, seller listings with image uploads, cart, order placement and order history.

## Important
This is an MVP prototype, not production-ready. No payment gateway, delivery integration, moderation, seller verification or hardened admin panel yet. Review and secure database policies before public launch. The existing `profiles` table should be inspected for its actual columns before running further SQL.

## Setup
1. Supabase Project Settings → API: copy Project URL and anon/public key (never use service-role key in client code).
2. Rename `.env.example` to `.env`, fill values:
   `VITE_SUPABASE_URL=https://...supabase.co`
   `VITE_SUPABASE_ANON_KEY=...`
3. Install Node.js and run:
   `npm install`
   `npm run dev`

## Deploy
Use Vercel or Netlify. Build command `npm run build`; publish directory `dist`. Set both VITE environment variables in the host settings.

## Supabase compatibility
The app expects public.products with seller_id, name, description, price_mwk, category, location, stock, image_url, active, created_at; public.orders and public.order_items as created by the earlier setup; and public.profiles matching auth user IDs. Product image uploads go into the `product-images` bucket under a folder named by the user's UUID. Confirm your actual database schema and policies first.
