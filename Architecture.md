<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<pre><code>React (Vite) SPA  ──HTTPS/REST──▶  Express API (TypeScript)  ──▶  MongoDB (Mongoose)
       ▲                                  │
       └────────── Socket.io ◀────────────┘   (live analytics, status, quiz state)
</code></pre>
<h2>Frontend (<code>frontend/</code>)</h2>
<ul>
<li>React + Vite, Tailwind CSS + shadcn/ui, Framer Motion</li>
<li>TanStack Query for server state, Zustand for client state</li>
<li>React Router for navigation, socket.io-client for live updates</li>
</ul>
<h2>Backend (<code>backend/src/</code>)</h2>

Folder | Purpose
-- | --
app/ | Express app and DB connection
config/ | config, Passport (Google OAuth), Cloudinary, plan catalog
middlewares/ | auth (JWT), admin, rate limiting, uploads, errors
modules/ | feature modules: auth, poll, response, analytics, form, form-response, form-analytics, dashboard, ai, admin, billing, branding, notification, session, site-analytics, user
routes/ | mounts all module routers under /api
socket/ | Socket.io server, rooms and broadcasts
jobs/ | background jobs (poll/form expiry)


<h2>Key ideas</h2>
<ul>
<li><strong>Share tokens</strong>: every poll/form gets a unique public link.</li>
<li><strong>Duplicate detection</strong>: IP hashing (salted) + session tracking.</li>
<li><strong>Auth</strong>: Passport Google OAuth + email/password, JWT access &amp; refresh tokens.</li>
<li><strong>Validation</strong>: Zod schemas on request bodies.</li>
<li><strong>Email</strong>: Resend for verification and password reset.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>