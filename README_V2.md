# GhostProof V2 – Secure Vault Extension

Built on V1 exactly. No V1 changes, only vault features added.

## What's New in V2

### Database
- locks table: + file_url, preview_url, viewed_count

### Dashboard
- Blurred 80x80 thumbnail on each card
- "Viewed X times" amber badge
- "Upload File" button (indigo outline)
- "Copy Vault Link" button (purple outline)

### Upload Modal
- Drag-drop zone (dashed border)
- Live progress: "12.3MB / 25MB"
- Progress bar with indigo fill
- "Generating secure preview..." spinner

### Vault Page (/vault/[id])
- Same V1 header style with avatar
- Blurred preview with "UNPAID" watermark (rotated -15deg)
- Info card: title | type | size | status | amount
- Pay button: h-16 gradient indigo-purple
- Trust row: Stripe/Razorpay | Instant Unlock | Direct Payment
- States: Expired, Paid (green download button)

## Design System (V1 Preserved)
- Background: #0a0a0a charcoal
- Cards: slate-800/60 backdrop-blur-xl
- Accent: #6366f1 blue-purple
- Typography: Inter + Space Grotesk
- Rounded: 3xl (24px)
- Mobile: h-16 buttons, full-width

## Setup
1. Run V1 setup first
2. Run new migration: supabase/migrations/002_vault.sql
3. Deploy – V2 routes auto-enable

## Files Added/Changed
- app/dashboard/page.tsx (updated)
- app/dashboard/upload-modal.tsx (new)
- app/vault/[id]/page.tsx (new)
- supabase/migrations/002_vault.sql (new)
- app/globals.css (updated bg to #0a0a0a)

All V1 files unchanged.
