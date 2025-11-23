# ROP API Starter (Enhanced)

Node.js/Express + SQLite service for **Reorder Point (ROP)** with CSV importers, Dockerfile, and Render config.

## Quick Start
```
npm i
cp .env.example .env
npm run seed
npm run dev  # http://localhost:3000/health
```

## Deploy on Render
- Add a **Disk** mounted at `/opt/render/project/data`
- Set `DB_PATH=/opt/render/project/data/data.sqlite`
- Build: `npm install`
- Start: `node src/server.js`

## Docker
```
docker build -t rop-api .
docker run -p 3000:3000 --env-file .env -v $(pwd)/data:/opt/render/project/data rop-api
```

## CSV Import Endpoints
- `POST /import/inventory-csv` (Content-Type: text/csv)
  - Columns: `sku,on_hand`
- `POST /import/sales-csv` (Content-Type: text/csv)
  - Columns: `sku,date,qty` (date=YYYY-MM-DD)
- Add header `x-api-key: <API_KEY>` if API_KEY is set in env.
