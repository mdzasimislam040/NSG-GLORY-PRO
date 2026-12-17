# NSG CHEATS – Final UI Update

- Reorganized the user dashboard into Home, Guild, Bots, Live Terminal, and Wallet/Profile screens.
- Added a fixed bottom navigation bar with active-tab feedback and transitions.
- Added a top-level Logout action (the Wallet/Profile logout remains available too).
- Added a read-only Live Terminal view showing the signed-in user's activity logs, refreshed with dashboard data every 3 seconds. It does not execute arbitrary shell commands.
- Added version display in the dashboard header, wallet/profile, and footer.
- Changed the local default web port from 20000 to 2008. Local URL: http://127.0.0.1:2008/
- Reorganized Admin Panel into Settings, Payments, and Users bottom-navigation tabs.
- Updated visible brand labels and generated guest nickname prefix to NSG / NSG CHEATS.
- Applied red/black accent styling and retained existing account, guild, wallet, payment, update, and bot dashboard routes.

Hosting note: hosting platforms that provide their own PORT environment variable override the local default port. The terminal is a log viewer, not an interactive system shell.
