-- WADI AL BHATTA Supabase setup
-- First create your admin in Authentication > Users, copy its UUID,
-- replace 5bff72c7-9d8e-4201-91b5-e1bfc2b1ed5d below everywhere, then run this in SQL Editor.
create table if not exists public.products (
 id uuid primary key default gen_random_uuid(),
 name text not null,
 category text,
 price numeric(12,3) not null check (price >= 0),
 description text,
 image_url text,
 created_at timestamptz not null default now()
);
alter table public.products enable row level security;
drop policy if exists "Public can view products" on public.products;
create policy "Public can view products" on public.products for select to anon, authenticated using (true);
drop policy if exists "Admin insert products" on public.products;
create policy "Admin insert products" on public.products for insert to authenticated with check (auth.uid() = '5bff72c7-9d8e-4201-91b5-e1bfc2b1ed5d'::uuid);
drop policy if exists "Admin update products" on public.products;
create policy "Admin update products" on public.products for update to authenticated using (auth.uid() = '5bff72c7-9d8e-4201-91b5-e1bfc2b1ed5d'::uuid) with check (auth.uid() = '5bff72c7-9d8e-4201-91b5-e1bfc2b1ed5d'::uuid);
drop policy if exists "Admin delete products" on public.products;
create policy "Admin delete products" on public.products for delete to authenticated using (auth.uid() = '5bff72c7-9d8e-4201-91b5-e1bfc2b1ed5d'::uuid);
insert into storage.buckets (id,name,public,file_size_limit,allowed_mime_types)
values ('product-images','product-images',true,5242880,array['image/jpeg','image/png','image/webp','image/gif'])
on conflict (id) do update set public=true,file_size_limit=5242880,allowed_mime_types=array['image/jpeg','image/png','image/webp','image/gif'];
drop policy if exists "Public view product images" on storage.objects;
create policy "Public view product images" on storage.objects for select to anon,authenticated using (bucket_id='product-images');
drop policy if exists "Admin upload product images" on storage.objects;
create policy "Admin upload product images" on storage.objects for insert to authenticated with check (bucket_id='product-images' and auth.uid()='5bff72c7-9d8e-4201-91b5-e1bfc2b1ed5d'::uuid);
drop policy if exists "Admin update product images" on storage.objects;
create policy "Admin update product images" on storage.objects for update to authenticated using (bucket_id='product-images' and auth.uid()='5bff72c7-9d8e-4201-91b5-e1bfc2b1ed5d'::uuid) with check (bucket_id='product-images' and auth.uid()='5bff72c7-9d8e-4201-91b5-e1bfc2b1ed5d'::uuid);
drop policy if exists "Admin delete product images" on storage.objects;
create policy "Admin delete product images" on storage.objects for delete to authenticated using (bucket_id='product-images' and auth.uid()='5bff72c7-9d8e-4201-91b5-e1bfc2b1ed5d'::uuid);
