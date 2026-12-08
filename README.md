# ENETUS Central Management System (Frontend Prototype)

## Run it
1. Extract the ZIP file.
2. Open `login.html` in Chrome, Edge or Firefox.
3. Choose a demonstration role and enter the workspace.
4. Use the left navigation to visit each page.

For a local web server, place the folder inside `xampp/htdocs/` and open:
`http://localhost/enetus_central_system/login.html`

## Pages included
- Login / demo role selection
- Central dashboard
- Eight leadership portfolios
- Membership & wellbeing
- Projects & innovation
- Tasks & approvals
- Operations & sustainability
- Impact & data
- Finance & administration
- Marketing & communication
- Partnerships & sponsorships
- Meetings
- Document centre
- Reports & analytics
- System settings

## Important limitations
This is a frontend-only prototype. Records are stored in the browser's localStorage, so they are not shared between different devices or browsers. The role selector is for demonstration and is NOT secure authentication. Do not store real personal, financial or confidential information in this prototype.

For a real central system, add a backend (for example PHP), a central MySQL database, server-side authentication and permission checks, audit logging, secure file storage, backups and HTTPS. JavaScript in the browser must never be trusted to enforce security by itself.

## Sender and caller identification
- Chat messages now show the sender's display name and mapped ENETUS department.
- Executive call room shows the caller's display name, department, call type and participants.
- Notification permission can be requested from Chat and Calls pages.
- Same-browser tabs can show a demo incoming alert when chat/call localStorage changes.

## Phone ringtone limitation
A normal website cannot read or force the ringtone selected in Android/iOS phone settings, nor can it reliably ring when closed. Browser notifications may use the sound configured by the phone/browser for that website; vibration and in-page alert sounds are subject to device/browser permissions. To deliver reliable incoming-call ringing while the app is in the background, production needs HTTPS, a service worker, Web Push notifications, a backend call-signalling service and native-app/PWA notification configuration. The operating system/user controls notification sounds and permissions.
