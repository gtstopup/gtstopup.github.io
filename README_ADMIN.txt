GTS TOP UP SHOP Admin setup

Files:
- index.html: updated customer order form; saves each order to Supabase then opens WhatsApp.
- admin.html: admin login and order dashboard.

Upload BOTH files to the root of https://github.com/gtstopup/gtstopup.github.io and commit.
Admin URL: https://gtstopup.github.io/admin.html
Admin email: sabbirahmed7714@gmail.com

Important: The Supabase SQL policies and Auth user must already exist. Keep the account password private. The browser key in these files is the publishable key, not a secret key.


Security note:
The public order form only INSERTs orders. It deliberately does not SELECT the new row or any order data, because public read access would expose customer details. Admin login reads and updates orders using the email-restricted RLS policies.

Before live use, test one low-value order and verify it appears in admin.html. Do not publish Supabase secret/service_role keys in browser files.
