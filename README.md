# AKPsi, Chi Gamma Chapter Website

<img width="1680" height="838" alt="Screenshot 2026-12-29 at 8 08 30 PM" src="https://github.com/user-attachments/assets/df1c5d83-6185-4ccc-9b46-1d7341a46dbe" />

Now live @ [ucsc-akpsi.com](https://www.ucsc-akpsi.com/) !


## Tech stack

| Layer | Tech |
|-------|------|
|  Frontend | Next.js, React, Tailwind CSS |
| Backend (Content management) | Admin Dashboard w/ Vercel + Supabase, NO backend server |
| Database | Supabase, PostgreSQL |
| Media Storage | Cloudinary |
| Deployment | Vercel |

## Deployment Architecture

```text
┌────────────────────────────────────────────────────────┐
│               Vercel (Next.js Website)                 │
└───────────────┬────────────────────────┬───────────────┘
                │                        │
        (API / Data Flow)          (Media Assets)
                ▼                        ▼
     ┌────────────────────┐    ┌────────────────────┐
     │    Supabase SDK    │    │   Cloudinary CDN   │
     └──────────┬─────────┘    └────────────────────┘
                │
        ┌───────┴───────┐
        ▼               ▼
   ┌──────────┐   ┌──────────┐
   │ Auth RLS │   │ Database │
   └──────────┘   └──────────┘
```

Developed by Psi Tech's Jaycob Pakingan, Ethen Dhanaraj, Haatim Ali, Sara Jain, and Chintan Patwardhan
