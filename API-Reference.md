<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Reference</h1>
<p>All routes are mounted under <code>/api</code>. 🔒 = needs JWT.</p>

Base path | Purpose
-- | --
/auth | Sign up, login, Google OAuth, refresh, verify email, reset password
/polls 🔒 | Create, list, update, delete your polls
/public/polls | Fetch a poll by share token to vote
/responses | Submit poll responses
/analytics 🔒 | Poll results and stats
/forms 🔒 | Create and manage forms / quizzes
/public/forms | Public form access (auth optional)
/form-responses | Submit form responses
/form-analytics 🔒 | Form results
/dashboard 🔒 | Dashboard overview
/ai 🔒 | AI assistant
/admin 🔒 | Admin-only tools
/billing 🔒 | Subscription and usage
/plans | Public plan catalog
/share | Branded share pages / previews
/site | Site analytics (auth optional)


<p>See each module's <code>*.route.ts</code> in <code>backend/src/modules/</code> for exact endpoints.</p></body></html><!--EndFragment-->
</body>
</html>