# Soteria-Calculator

A motor insurance rate calculator for Soteria Insurance Services. A static HTML/CSS/JS
frontend collects Sum Insured, Vehicle Class, Body Type, and Top-up/Commission, then
calls an ASP.NET Core Web API that computes the full premium breakdown (Own Damage/Theft,
Third-Party Liability, Personal Accident, taxes, and Gross Premium).

## Project structure

```
frontend/   Static site: index.html, css/styles.css, js/script.js
backend/    ASP.NET Core Web API (SoteriaCalculator.Api)
```

The two are independent — the frontend calls the backend over HTTP and can be hosted
anywhere that serves static files.

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Any modern browser

## Running locally

1. Start the API:
   ```
   cd backend
   dotnet run
   ```
   It listens on `http://localhost:5024` (see `backend/Properties/launchSettings.json`).

2. Open `frontend/index.html` directly in a browser (or serve the `frontend/` folder
   with any static file server, e.g. VS Code's Live Server).

The frontend is hardcoded to call the API at `http://localhost:5024` — see
`API_BASE_URL` at the top of `frontend/js/script.js`.

## Rating logic

Implemented in `backend/Services/PremiumCalculationService.cs`:

- **Own Damage/Theft** = fixed issuance rate × Sum Insured + Top-up/Commission, where
  the rate depends on Vehicle Class (Private Car, Hybrid/EV, or Commercial Vehicle).
- **Third-Party Bodily Injury / Property Damage** — fixed amounts (₱420 / ₱1,245).
- **Personal Accident** and **Deductible** — looked up by Body Type.
- **Documentary Stamps (12.5%)**, **VAT (12%)**, **Local Government Tax (0.48%)**, and
  a flat **Road Side Assistance (₱150)** are applied on top of the Basic Premium to
  produce the Gross Premium.

All rates are internal business constants, not user-editable from the form.

## Deployment

### Backend → MonsterASP

1. Publish a release build: `dotnet publish backend -c Release -o publish`.
2. Upload the contents of `publish/` per MonsterASP's deployment instructions for
   ASP.NET Core apps.
3. Note the live URL MonsterASP assigns to the API (e.g.
   `https://soteria-calculator.runasp.net`).
4. CORS is already wide open (`AllowAnyOrigin` in `Program.cs`), so no backend changes
   are needed to accept requests from the Firebase-hosted frontend.

### Frontend → Firebase Hosting

1. Update `API_BASE_URL` in `frontend/js/script.js` to the MonsterASP URL from the
   step above.
2. From the `frontend/` folder:
   ```
   firebase init hosting   # public directory: . (current folder)
   firebase deploy
   ```

Remember to point `API_BASE_URL` back to `http://localhost:5024` (or keep a separate
branch/commit) when developing locally again.
