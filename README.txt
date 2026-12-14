AZRUDDIN MANAGEMENT SYSTEM — PRE-LIVE FEATURE BUILD

This is a frontend prototype for the new Supabase project only. It adds account classification (regular/court_case/government), account-level JE assignment/reassignment, and audit history screens.

Important: This is not yet production-ready. Before live use, finish secure role authorization for JE assignment rules, verify RLS policies, create SDO/JE Auth users and matching profiles, test audit triggers and assignment overrides, add import/export/PDF workflows, and validate against sample Excel files. Do not upload real office data until those checks pass.

Open index.html from a static host after deployment. Enter only the new project's Supabase URL and publishable key (never service-role/secret keys).
