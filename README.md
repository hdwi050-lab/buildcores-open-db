# BuildCores Open DB — Cloudflare Pages Edition

Open-source PC components database, optimized for deployment on **Cloudflare Pages**.

> Original data from [buildcores/buildcores-open-db](https://github.com/buildcores/buildcores-open-db)

## 🚀 Quick Deploy

Deploy directly to Cloudflare Pages:

```bash
# Install wrangler
npm install -g wrangler

# Login to Cloudflare
wrangler login

# Deploy
wrangler pages deploy . --project-name=buildcores-open-db
```

Or connect this repo in the Cloudflare Pages dashboard (Framework preset: **None**, Build command: *empty*, Build output directory: **/**).

## 📊 Data

- **49,000+** PC components
- **32** categories (CPU, GPU, RAM, Motherboard, PSU, Storage, and more)
- All data in **JSON** format
- **CORS enabled** — use from any frontend

## 🔌 API Usage

```javascript
// Get all categories
const cats = await fetch('/categories.json').then(r => r.json())

// List all CPUs
const cpus = await fetch('/open-db/CPU/index.json').then(r => r.json())

// Get specific part
const part = await fetch('/open-db/GPU/12345.json').then(r => r.json())
```

## 📁 Structure

```
/
├── index.html          # Landing page & data browser
├── categories.json     # Category summary
├── _headers            # CORS & cache headers
├── open-db/            # All component data
│   ├── CPU/
│   ├── GPU/
│   ├── RAM/
│   └── ... (32 categories total)
├── schemas/            # Data schemas
├── scripts/            # Utility scripts
└── docs/               # Documentation
```

## 📝 License

Data is licensed under the original BuildCores Open DB license. See `LICENSE.txt`.
