<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Deployment</h1>

Part | Host | Notes
-- | -- | --
Frontend | Vercel | SPA rewrites in frontend/vercel.json
Backend | Render (web service) | Persistent process needed for WebSockets
Database | MongoDB Atlas | Set MONGODB_URI


<h2>Checklist</h2>
<ol>
<li>Set all backend variables from [[Environment Variables]] on Render (<code>ENVIRONMENT=production</code>).</li>
<li>Build command <code>npm install &amp;&amp; npm run build</code>, start command <code>npm start</code> (in <code>backend/</code>).</li>
<li>On Vercel, set root to <code>frontend/</code> and add the <code>VITE_*</code> variables.</li>
<li>Point <code>CLIENT_URL</code> / <code>BACKEND_URL</code> at the production domains and update Google OAuth redirect URIs.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>