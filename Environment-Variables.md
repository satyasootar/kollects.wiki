<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Environment Variables</h1>
<h2>Backend (<code>backend/.env</code>)</h2>

Variable | Description
-- | --
PORT | API port (default 3030)
ENVIRONMENT | development / production
BACKEND_URL | Public URL of the API
CLIENT_URL | Frontend URL (CORS, OAuth redirects, emails)
MONGODB_URI | MongoDB connection string
JWT_SECRET | Long random secret for signing tokens
JWT_EXPIRES_IN, ACCESS_TOKEN_EXPIRY, REFRESH_TOKEN_EXPIRY | Token lifetimes
IP_HASH_SALT | Salt for hashing voter IPs
RESEND_API_KEY, FROM_EMAIL | Transactional email
GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET | Google OAuth
CLOUDINARY_CLOUD_NAME, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET | Image and file uploads
MISTRAL_API_KEY, MISTRAL_BASE_URL, MISTRAL_MODEL | AI assistant
ADMIN_EMAILS | Comma-separated emails with admin access


<blockquote>
<p>Never commit real secrets. Use <code>.env.example</code> for placeholders only.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>