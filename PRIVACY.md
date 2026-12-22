# KANTH 2.0 Privacy Notes

KANTH 2.0 stores account-specific habit information in a Supabase project configured by the site operator. The app stores daily checklist states, water totals, reflections, priorities, mood selections, custom timelines and custom habit names.

- Users authenticate through Supabase Auth using Google or email/password.
- Private records are associated with the authenticated Supabase user ID.
- Row Level Security policies restrict each account to its own rows.
- The app does not intentionally publish habit data or expose a public profile.
- Browser local storage is used for a small per-account/date cache and the theme preference. It is not a substitute for cloud backup.
- Users should sign out on shared devices.
- Account/data deletion can be performed by the project operator through Supabase Auth; deleting an auth user cascades to their records.

Before a public launch, the site owner should publish a complete privacy policy and terms appropriate to their audience, jurisdiction, contact details, data retention practices, and any applicable legal requirements. This file is a technical privacy summary, not legal advice.
