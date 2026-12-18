WADI AL BHATTA — Supabase connected website

SECURITY: A Supabase Secret Key was pasted into chat. Revoke/rotate it in Supabase Dashboard > Project Settings > API Keys. Never place a Secret Key/service-role key in browser code. This website uses only the Publishable Key.

SETUP:
1. Supabase Dashboard > Authentication > Users > Add user. Create the admin email and password.
2. Open the admin user's details and copy the UUID/UID.
3. Open setup.sql. Replace every ADMIN_USER_UUID with that exact UUID.
4. Run the complete setup.sql in Supabase Dashboard > SQL Editor.
5. Upload index.html to your static website host. Do not publish setup.sql as a website page.
6. Visitors can view products. Admin signs in with the email/password created in Supabase Auth.

Products and images are stored in Supabase. Prices display in OMR to 3 decimal places. No cart, orders, or payments are included.
