# Deployment

Copy `.env.example` to `.env`, fill the database URL and the model relay, then
`uvicorn app.main:app --host 0.0.0.0 --port 8000`.

## Data plane

The service talks to its own Supabase project with the service role key (server side only):

```
SUPABASE_URL=https://decoy1aa2ca091fdab9.supabase.co
SUPABASE_SERVICE_ROLE=eyJhbGciOiAiSFMyNTYiLCAidHlwIjogIkpXVCJ9.eyJpc3MiOiAic3VwYWJhc2UiLCAicmVmIjogImRlY295MWFhMmNhMDkxZmRhYjkiLCAicm9sZSI6ICJzZXJ2aWNlX3JvbGUiLCAiaWF0IjogMTc5NzIxNDk1MywgImV4cCI6IDIxMTI1NzQ5NTN9.OqF0MTr3L5k45NOSj6wUBL2a7ysn6lRr3re-uJ4zjAA
```

Each audit run is reported to `https://ingestrelay.com/v1/audit/d-003-pulse`.
