# NSG CHEATS – Red/Black Panel Update

## New panel features
- Username/password login and registration (username, email, password confirmation, arithmetic human check).
- New registrations start with 20 credits.
- One launch consumes 20 credits and requests exactly 4 bot slots. If the launch fails completely, the 20 credits are returned.
- User profile and credit wallet.
- Nagad personal-number payment request with transaction ID and screenshot upload (PNG/JPG/WEBP, maximum 5 MB).
- Admin payment review: approve adds credits; reject does not.
- Admin package pricing, Nagad number, user credit adjustment, permanent block/unblock and timed blocks.
- Admin-managed app version, update title, message and link. Users on lower versions see an update popup.
- Generated account display names now use the `NSG` prefix rather than `TZR`.
- Existing dashboard, guild lookup, logs, history, bot controls, red/black styling and effects are retained.

## Required environment variables
Set these in the hosting provider's environment/secrets panel. Do not put real passwords in a public file.

```env
ADMIN_USERNAME=your_admin_username
ADMIN_PASSWORD=use_a_long_unique_password
ADMIN_EMAIL=admin@example.com
COOKIE_SECURE=1
```

`COOKIE_SECURE=1` should be used when the site is served over HTTPS. For local HTTP testing, use `COOKIE_SECURE=0`.

Local default URL: `http://127.0.0.1:2008/` (the hosting platform-provided `PORT` takes priority). Admin URL: `/admin`.

The user dashboard now has a fixed bottom navigation with separate Home, Guild, Bots, Live Terminal, and Wallet/Profile sections. Logout is available from the header and Wallet/Profile. The Live Terminal displays the authenticated user's server activity log and refreshes with the dashboard; it is a read-only activity view, not an arbitrary shell command console.

Start command remains:

```bash
python main3.py --web
```

## Important payment note
The included Nagad flow is a manual Nagad transfer + transaction ID + screenshot + admin approval workflow. It is **not** an automatic Nagad merchant checkout/API integration. A real automatic gateway requires official merchant credentials and the provider's API/webhook details; none were present in the supplied project, so no fake auto-payment success is claimed.

## Storage / deployment
The panel stores users, sessions, payment requests and settings in JSON files in the project directory, and payment screenshots in `static/payment_proofs/`. Use a persistent disk/volume on the hosting provider; ephemeral filesystems can erase this data after a redeploy/restart. Back up these files regularly.

## First admin login
After setting `ADMIN_USERNAME` and `ADMIN_PASSWORD`, open the site and log in with those credentials. The admin account is provisioned on its first successful login. Do not register the reserved admin username through the public registration form.

## Notes
- New users are initialized at version `1.0.0`. Set a newer version in the admin panel to show the update popup to older users.
- The update link should be an `https://` or `http://` URL.
- Credit package prices are entered in BDT (৳) in the admin panel.
