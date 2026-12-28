# Vercel release
This branch serves the Lela frontend from MeshacDrax/Lela-Secondary-School commit 1a51f32. Use production-school for releases of these Vercel sites. The original main branch contains a different app version.

Vercel proxies /health and /api/* to the existing Lela production backend. This keeps the database, credentials and authorization on the school API. Leave VITE_OFFLINE_DEMO and VITE_API_BASE_URL unset. Never add database credentials to this frontend.
