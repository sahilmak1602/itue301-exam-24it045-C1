# MediSlot Clinic Appointment Booking System
React + Express + MongoDB. Set B.

## Run (Windows CMD)
1. Open backend: `cd backend`, `npm install`, `copy .env.example .env`.
2. Edit `.env`: use your MongoDB Atlas connection string or local MongoDB, and a private random JWT secret. Never commit this file.
3. `npm run seed`, then `npm start`.
4. In another terminal from project root: `cd frontend`, `npm install`, `copy .env.example .env`, `npm run dev`.
5. Open http://localhost:5173. Register a patient. Demo doctor: doctor@medislot.test / Doctor123! (local test only; change before public deployment).

## Task 2: bundle measurement (fill actual results)
Temporarily replace `const DoctorPanel=lazy(()=>import('./pages/DoctorPanel'));` in src/main.jsx with `import DoctorPanel from './pages/DoctorPanel';` and run npm run build. Record main JS size. Restore lazy version and build again. Use npm run preview and DevTools Network Slow 3G, disable cache, log in as doctor and inspect chunk.

| Build | Main JS size |
|---|---|
| Eager | Pending measurement |
| Lazy | Pending measurement |

## Task 3: Richardson maturity
Level 2: resource URLs, HTTP verbs and meaningful HTTP status codes. No hypermedia controls, so not Level 3.

## Task 5: cache measurements
GET http://localhost:5000/api/v1/doctors in Postman. Wait 61 seconds or toggle doctor availability with authenticated PATCH between MISS/HIT pairs. Record actual milliseconds.

| Run | MISS ms | HIT ms |
|---|---|---|
| 1 | Pending | Pending |
| 2 | Pending | Pending |
| 3 | Pending | Pending |
| Average | Pending | Pending |

Interpretation: fill after measuring. HIT avoids MongoDB access and is expected to be faster.

## Scaling analysis
Each instance has a separate node-cache, so invalidation on one instance leaves stale data on others; use shared Redis. EventEmitter is local and non-durable; use a durable message queue and independent reminder workers. A read-before-write clash check races across instances; enforce an atomic unique partial index for active slots (implemented here). Shared persistence, cache and queue allow stateless API instances behind a load balancer.

## Evidence checklist
Capture real screenshots: appointment cards with both filters; POST booking 201; repeat booking 409; separate DoctorPanel build chunk and Slow 3G network; X-Cache MISS/HIT; console POST 201 before REMINDER done; saved Appointment in Compass/Atlas; invalid input 400 or duplicate email 409. Submit your own report and actual final commit SHA. No fabricated evidence.
