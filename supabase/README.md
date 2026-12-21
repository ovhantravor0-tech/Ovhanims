# Ovhanims — Supabase Database

This folder contains the database documentation and migration history for Ovhanims.

## Existing project

- Supabase project: `Ovhanims-Database`
- Project reference: `mvddnjujmzopfdchhqyh`
- Database schema: `public`
- Database region: `eu-west-1`

## Database inventory

The existing database contains 25 public tables covering:

- Businesses and memberships
- User profiles and preferences
- Products, categories and units
- Inventory and stock movements
- Sales, sale items and payments
- Purchases and suppliers
- Customers and employees
- Expenses and audit logs
- Currencies and payment methods
- Languages and translations
- Notifications and inventory alerts

## Security

All 25 public tables have Row Level Security enabled.

The database also has:
- Business membership access checks.
- Business role checks.
- Automatic profile creation for new users.
- Automatic owner membership creation for new businesses.
- Table-level permissions and foreign-key constraints.

## Migration safety

The existing production database must not be reset or recreated.

Any initial schema baseline must be treated as documentation of the existing database, not as a migration to execute against production.

Review every future migration before deployment.

Never commit passwords, access tokens, service-role keys, or other secrets to this repository.

## Current status

Database inventory collected. Full baseline migration is still being prepared and verified.
