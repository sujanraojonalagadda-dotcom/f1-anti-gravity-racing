# Deployment Configuration Plan

To make the app publicly accessible ("deploy" it), we will configure:
- **Client (Frontend)**: Vercel (Static hosting for Vite/React).
- **Server (Backend)**: Render (Node.js web service).

## Changes Required

### 1. Client Configuration (`client/`)
- Ensure `package.json` has `"build": "vite build"`.
- Create `vercel.json` to handle client-side routing rewrites.
- Update `useNetwork.ts` to point to the *production* server URL instead of `localhost:3000`.
    - *Strategy*: Use `import.meta.env.VITE_SERVER_URL` with a fallback.

### 2. Server Configuration (`server/`)
- Ensure `package.json` has `"start": "node index.js"`.
- Ensure `index.js` uses `process.env.PORT` instead of hardcoded `3000`.
- Add `render.yaml` (Infrastructure as Code) or just provide instructions.

### 3. Documentation
- Create `DEPLOYMENT.md` with step-by-step instructions.

## Verification
- User will need to push to GitHub and link to Vercel/Render. I cannot execute this final step for them.
