# creek-watch — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| feed | USGS Water Services (stream discharge and gage height) | health score and high/low-flow signals | public | terms per `README.md:106` | live | none | yes |
| feed | National Weather Service API (`api.weather.gov`) | temperature, forecast, alerts | public | public domain per `README.md:107` | live | none | yes |
| feed | Open-Meteo | rain in the past and next 24 h (model estimate) | free API | non-commercial use; CC BY 4.0 (`README.md:108`) | live | none | yes |
| feed | RiverDB (volunteer water tests) | water-quality history | public | terms per `README.md:109` | live | none | yes |
| feed | CEDEN via data.ca.gov (2024 Regional Board E. coli study) | dated history on Wolf Creek | public | terms per `README.md:110` | live | none | yes |
| feed | CDEC (California DWR) | South Yuba flow and Englebright storage, context only | state public data | credited; see `README.md:111` | live | none | yes |
| feed | OpenStreetMap and Overpass | base map, creek lines, access sites | public | ODbL (`README.md:112`) | live | none | yes |
| feed | County emergency alerts, AwareCA, NWS Wireless Emergency Alerts | alert sources named in the alert model | unclear | unclear | unclear | none | unclear |
| support | Web Push services (FCM, Mozilla; Apple and Windows endpoints) | push alerts to subscribers | unclear | unclear | live | VAPID key pair (env `CREEKWATCH_VAPID_PRIVATE`, `CREEKWATCH_VAPID_PUBLIC`) | no |

## Where this came from

- Sources table: `README.md:106-112`
- USGS cadence: `README.md:76`
- Alert sources: `backend/creekwatch/alerts/model.py:33`
- Push services: `backend/creekwatch/alerts/push.py:45`, `backend/creekwatch/alerts/push.py:105`, `backend/creekwatch/alerts/push.py:298-303`

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
