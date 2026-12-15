# Tredex Outreach

Static Shopify prospect outreach dashboard backed by Supabase.

- Supabase magic-link sign-in and owner-scoped Row Level Security.
- CSV import, email validation, duplicate suppression, and batches of up to 100 contacts.
- Successful new imports archive the previous active import; archived imports remain available and can be restored.
- All / Pending / Sent message pipeline with editable subject and body.
- "Open email app" uses a `mailto:` link with recipient, subject, and body prefilled. The device opens its default mail handler (Gmail if configured as the default).
- Opening the composer does not mark a message sent. The user must confirm after manually sending.

## Deploy on Vercel
Import this repository into Vercel as a static site. Leave the build command empty and use the repository root as the output directory.

## Supabase setup
The existing project URL and publishable key are configured in `index.html`. Configure Supabase Auth Site URL and Redirect URLs to include the deployed Vercel URL. The app uses existing owner RLS policies on `imports`, `campaigns`, `contacts`, `message_batches`, and `outreach_messages`.

CSV requires an `email` column. Recognized optional fields: `first_name`, `last_name`, `store_name`, `store_domain`, `website_url`; aliases such as `Name`, `Website`, `Store URL`, and `Company` are also accepted.
