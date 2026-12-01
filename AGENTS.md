# Project architecture
- Keep the home page's Three.js scene isolated in `src/components/NetworkGlobe.tsx` so page content remains independent of WebGL.
- Handle section hashes in shared navigation so calls to action from every page reach their intended home section.
- Deploy the Vite-built static site through an explicit Wrangler assets configuration so Cloudflare does not need to rewrite the Vite config interactively.