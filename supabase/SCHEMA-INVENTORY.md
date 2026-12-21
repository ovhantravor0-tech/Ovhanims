
# Ovhanims — Database Schema Inventory

## 1. Project information

- Project: Ovhanims-Database
- Supabase project reference: `mvddnjujmzopfdchhqyh`
- Database schema: `public`
- Region: `eu-west-1`
- Database engine: PostgreSQL
- Inventory status: Existing database inspected

**Important:** This document records the existing database. It is NOT an executable migration. Do not use it to reset, recreate, or overwrite the production database.

## 2. Existing tables

The public schema contains 25 tables.

### Business and user management
- `businesses` — business details and settings.
- `business_members` — users and their business roles.
- `profiles` — user profile information.
- `employee_invitations` — employee invitation records.
- `employees` — business employee records.
- `user_preferences` — personal application preferences.

### Products and inventory
- `products` — product details, prices and stock quantities.
- `product_categories` — business product categories.
- `product_units` — units of measurement.
- `stock_movements` — inventory movement history.
- `inventory_alert_settings` — stock alert configuration.

### Sales and payments
- `sales` — sales transactions and receipt information.
- `sale_items` — individual products in a sale.
- `sale_payments` — payments recorded against sales.

### Purchases and suppliers
- `purchases` — purchase transactions.
- `purchase_items` — products included in purchases.
- `suppliers` — supplier records.

### Customers and expenses
- `customers` — customer records.
- `expenses` — business expenses.

### Configuration and localization
- `business_currencies` — currencies enabled for each business.
- `business_payment_methods` — available payment methods.
- `app_languages` — supported application languages.
- `app_translations` — translated application text.
- `notification_preferences` — user notification settings.

### Audit
- `audit_logs` — business activity records.

## 3. Important database relationships

The existing foreign keys establish these relationships:

- A business can have multiple members.
- A business can have multiple products, categories and units.
- A business can have multiple customers and suppliers.
- A business can have multiple employees and invitations.
- A business can have multiple sales and purchases.
- A sale can contain multiple sale items.
- A sale can have multiple payment records.
- A purchase can contain multiple purchase items.
- Products can be referenced by sale items and purchase items.
- Products can have multiple stock movement records.
- User profiles and preferences are associated with authentication users.
- Application translations reference supported languages.

The database uses UUID identifiers for most business records.

## 4. Security and Row Level Security

Row Level Security (RLS) is enabled on all 25 public tables.

Existing security functions:

- `has_business_access(target_business uuid)`
- `has_business_role(target_business uuid, allowed_roles text[])`
- `add_business_owner()`
- `handle_new_user()`

Existing triggers:

- `on_auth_user_created` — creates a profile when an authentication user is created.
- `on_business_created` — adds the creator of a business as its owner.

Existing policies provide business-member access, owner/admin checks, user-specific profile access, and user preference access.

**Security review required:** Some existing policies allow all active business members to manage records. Role-based restrictions should be reviewed before production use.

## 5. Indexes and constraints

The database contains primary keys, foreign keys, unique constraints and check constraints.

Important indexed fields include:

- Business membership by user.
- Products by business.
- Customers by business.
- Suppliers by business.
- Sales by business and creation date.
- Expenses by business and expense date.
- Stock movements by business and creation date.
- Audit logs by business and creation date.

Unique constraints protect business-specific records such as product SKUs, category names, payment methods, currencies and receipt numbers.

## 6. Application integration requirements

The application must eventually use Supabase as its actual data source.

Required integration work includes:

1. Authentication and user sessions.
2. Business and membership loading.
3. Business-specific product management.
4. Inventory and stock movement synchronization.
5. Sales and purchase transactions.
6. Customer and supplier management.
7. Expenses and reports.
8. Business settings and preferences.
9. Language and translation loading.
10. Notification preferences.

Sales must not reduce stock below zero. Low-stock warnings should be displayed when stock reaches the configured reorder level.

Stock changes and sale records should be handled securely and consistently, preferably through reviewed database transactions or RPC functions.

## 7. Migration safety rules

- Never reset the existing production database to establish a baseline.
- Never run an unverified migration against production.
- Do not commit passwords, access tokens, service-role keys or other secrets.
- Review SQL changes before deployment.
- Preserve existing business data.
- Test database changes before production deployment.
- Keep automatic production deployment disabled until migrations have been reviewed.

## 8. Current status

The existing database structure has been inventoried.

The full executable schema baseline has not yet been generated or verified.

Future migration files must be based on the actual database definitions, including exact columns, defaults, constraints, indexes, functions, triggers, policies and permissions.
