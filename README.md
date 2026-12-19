# NoSkipAI — Web Client

Web client for NoSkipAI, a medication-adherence companion. Patients track doses and
talk to an AI assistant; doctors and family members see adherence and risk from
their own dashboards.

[![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)](src/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](tsconfig.json)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-components-000000)](components.json)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Screens

| Route | For |
|---|---|
| `Landing`, `Login` | Public |
| `Medications`, `AddMedication` | Patient — regimen management |
| `Adherence` | Patient — dose history, `RiskGauge` and `RiskBadge` |
| `Chat` | Patient — AI assistant |
| `DoctorDashboard` | Clinician — patients ranked by adherence risk |
| `FamilyDashboard` | Caregiver — a relative's adherence at a glance |

`ProtectedRoute` gates by role via `useAuth`; `i18n/LangProvider` supplies
translations from `i18n/translations.ts`.

## API layer

`src/api/` currently holds a mock implementation (`mockApi.ts`, `mockData.ts`)
behind the types in `types.ts`, so the UI runs standalone. Swapping in the real
[noskipai-backend](https://github.com/Baxrom0311/noskipai-backend) means replacing
that one module, not the screens.

## Run

```bash
npm ci
npm run dev
```

## Related

- [noskipai-backend](https://github.com/Baxrom0311/noskipai-backend) — FastAPI API
- [v0-noskipai-mobile-app](https://github.com/Baxrom0311/v0-noskipai-mobile-app) — Flutter app

## License

MIT — see [LICENSE](LICENSE).
