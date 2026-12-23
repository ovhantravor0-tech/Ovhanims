 
# Ovhanims

**Multi-Business Inventory Management and Point of Sale System**

Ovhanims is a modern business management platform designed to help businesses manage their daily operations from one central workspace.

## Planned Features

- Multi-business management
- Employee accounts and permissions
- Product catalogue
- Inventory and stock tracking
- Point of Sale (POS)
- Sales and order management
- Editable transaction prices
- Automatic totals and calculations
- Customisable printable receipts
- Suppliers and purchasing
- Customer management
- Expenses and financial reports
- Multiple currencies
- Branch and warehouse management
- Audit logs

## Technology

- HTML
- CSS
- JavaScript
- Supabase
- Cloudflare Pages

## Project Status

Initial frontend foundation created.

Database integration and functional business modules are planned.
OVHANIMS STAFF INVITATIONS - DEPLOYMENT NOTES

Included:
- Ovhanims-updated.html: frontend integration (provided separately)
- 20261223_staff_invitations.sql: migration for branch-bound invitations and secure acceptance
- supabase/functions/invite-employee/index.ts: server-side invitation sender

Required deployment steps:
1. Run 20261223_staff_invitations.sql in the Supabase SQL Editor.
2. Deploy the Edge Function:
   supabase functions deploy invite-employee
3. Ensure the project has its standard SUPABASE_URL, SUPABASE_ANON_KEY and SUPABASE_SERVICE_ROLE_KEY Edge Function secrets. Never put the service-role key in the HTML.
4. In Supabase Auth > URL Configuration, allow https://ovhanims.ovhanims.workers.dev as a redirect URL and configure SMTP/email delivery.
5. Publish the updated HTML to the live Cloudflare Pages/Workers site.

Workflow:
- Owner/admin invokes the Edge Function; it verifies the caller role and branch on the server.
- New email addresses receive Supabase Auth invitation email. Existing Auth users get a pending invitation record and must sign in with that email to accept.
- On verified sign-in, the frontend calls accept_pending_employee_invitation(). The database checks the verified account email, invitation expiry and branch, then creates business and branch membership and records an audit event.

Important:
- The function requires the Supabase CLI and a linked project to deploy.
- Email sending for new users depends on the project's Auth email/SMTP configuration.
- The SQL migration must run before the Edge Function is used because it adds employee_invitations.branch_id.

## Project Name

Ovhanims
