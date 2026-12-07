# The Sweetest Think
```
npm install
npm run dev        # http://localhost:5173
```
Demo logins (password `demo123`): owner@ manager@ inventory@ kitchen@ delivery@ support@ customer@ `sweetest.demo`

## Connecting your backend
Set `VITE_USE_MOCK=false` and `VITE_API_BASE_URL` in `.env`. Service files in `src/services/*` already call the endpoints from your spec
(`/auth/login`, `/products`, `/orders/:id/status`, `/inventory/:id`, `/dashboard/:role` ...). Delete `mockServer.ts` when done.

## Security notes
- `ProtectedRoute` and hidden buttons are UX only. `mockServer.ts` shows the server-side pattern: decode token -> check permission -> 403.
- Your real backend must verify the JWT signature, hash passwords (bcrypt/argon2) and write audit logs.
- Payments: use a gateway's hosted checkout/tokens; never store card data.
