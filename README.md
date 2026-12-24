# PHC Bridge 2.0

An offline-first referral demo connecting primary health centres, hospitals and community health officers. Follow a synthetic patient from referral through hospital review and follow-up.

![React](https://img.shields.io/badge/React-202C3B?style=for-the-badge&logo=react&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-6141C8?style=for-the-badge&logo=vite&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-007E72?style=for-the-badge&logo=fastapi&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-155E92?style=for-the-badge&logo=sqlite&logoColor=white)

[**Referral service**](./backend/services/referral_service.py) · [**Offline queue**](./frontend/src/utils/indexedDB.js) · [**Lifecycle tests**](./tests/test_e2e_lifecycle.py)

## Run locally

Use a Python virtual environment and Node.js with npm. Start both terminals at the repository root so Python can import the `backend` package.

**Referral API**

```sh
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.app:app --reload --port 8000
```

The [startup routine](./backend/app.py) seeds the demo database. The [default configuration](./backend/core/config.py) uses SQLite. Open the [API documentation](http://localhost:8000/docs) to inspect the endpoints.

**Web client**

```sh
cd frontend
npm ci
npm run dev
```

Open the Vite URL. Set `VITE_API_URL` in `frontend/.env.local` if the API runs somewhere other than `http://localhost:8000`.

## Walk through a referral

Use the [seeded accounts](./backend/seed.py) with the local demo password `demo123`.

| Role | Username | Action |
| --- | --- | --- |
| PHC doctor | `phc` | Register a synthetic patient and dispatch a referral |
| Hospital doctor | `hospital` | Acknowledge the handoff, record an outcome and send a back-referral |
| Community health officer | `cho` | Record a visit and complete the follow-up |
| Administrator | `admin` | Review facility workload and audit records |

## Verify offline sync

Sign in as the PHC doctor before switching the browser’s Network panel to **Offline**. Dispatch a test referral and check that the app queues it locally. Restore connectivity, use **Sync Offline Queue** if needed and confirm that the hospital receives the referral once.

See the [sync endpoints](./backend/api/sync.py), [FHIR adapter](./backend/interop/fhir_adapter.py) and [test suite](./tests/) for implementation details.

**Clinical scope** — Use synthetic records only. The demo does not diagnose, prescribe or replace clinical review. The interoperability adapters demonstrate data exchange and do not establish approval for clinical use.
