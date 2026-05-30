# ⬡ VaultStream

Private video sharing — upload a video, get a secret link, share it with friends. Only people with the link can watch.

## Features
- Upload videos up to **1 GB**
- Generates a **private UUID-based link** — no link = no access
- Full video player with seek support (HTTP range requests)
- Clean dark UI

---

## 🚀 Deploy in 5 Minutes (Free on Render)

### Step 1 — Push to GitHub
1. Create a new repo on [github.com](https://github.com/new)
2. Upload the entire `vaultstream` folder contents

```bash
git init
git add .
git commit -m "initial"
git remote add origin https://github.com/YOUR_USERNAME/vaultstream.git
git push -u origin main
```

### Step 2 — Deploy on Render (Free)
1. Go to [render.com](https://render.com) and sign up
2. Click **New → Web Service**
3. Connect your GitHub repo
4. Render will auto-detect `render.yaml` — click **Deploy**
5. Add a **Disk** in the service settings:
   - Name: `uploads`
   - Mount path: `/app/server/uploads`
   - Size: 10 GB (free)

Your app will be live at `https://vaultstream-xxxx.onrender.com` 🎉

---

## 🚂 Alternative: Deploy on Railway

1. Go to [railway.app](https://railway.app) and sign up
2. Click **New Project → Deploy from GitHub repo**
3. Select your repo — Railway reads `railway.toml` automatically
4. Add a **Volume** (Volumes tab) mounted at `/app/server/uploads`
5. Done! Railway gives you a free URL

---

## 💻 Run Locally

```bash
# Install dependencies
cd server && npm install
cd ../client && npm install

# Run both (two terminals)
cd server && npm run dev      # Terminal 1 → http://localhost:3001
cd client && npm start        # Terminal 2 → http://localhost:3000
```

---

## ⚠️ Important Notes

- **Videos are stored on the server disk.** If you redeploy without a persistent disk, uploads are lost. Always attach a persistent disk/volume on your host.
- The video store is **in-memory** (resets on restart). For production with persistence, replace `videoStore` in `server/index.js` with a SQLite/Postgres database.
- The link is private by obscurity — anyone who has the UUID token can watch. There is no password protection by default.

---

## Upgrade Ideas
- Add password protection per video
- Use Cloudflare R2 / AWS S3 for storage instead of disk
- Add expiry dates to links
- Add a simple admin dashboard
