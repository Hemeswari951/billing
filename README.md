# Valarmathi Industries - Billing Software

```
valarmathi_industries/
  backend/    Node.js + Express + PostgreSQL API   (port 5000)
  frontend/   Flutter app (go_router)              (Chrome / Android / Windows)
```

## 1. Backend (start this first)

```bash
cd backend
cp .env.example .env          # PowerShell: Copy-Item .env.example .env
# Edit backend/.env with your PostgreSQL password and a private JWT_SECRET
npm install
npm run setup                 # creates valarmathi_billing, schema, migrations, and demo users
npm run dev                   # API listens on http://localhost:5000/api
```

## 2. Frontend

```bash
cd frontend
flutter pub get
flutter run -d chrome
```

* Android emulator reaches the PC automatically (10.0.2.2:5000).
* Another PC / phone:  `flutter run --dart-define=API_BASE_URL=http://<PC-IP>:5000/api`
* Without backend (old mock data):  `flutter run -d chrome --dart-define=USE_BACKEND=false`

## Demo logins (username or mobile number, not email)

| Role | Username | Mobile | Password |
|---|---|---|---|
| Owner | owner | 9000000001 | owner123 |
| Sub Admin | subadmin | 9000000002 | sub123 |
| Billing Staff | billing | 9000000003 | bill123 |

Backend details: `backend/README.md`
