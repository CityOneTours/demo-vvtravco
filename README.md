# Wayfare – Travel CRM demo frontend

A responsive React + Vite frontend recreated from the supplied Wayfare demo website. It includes a travel CRM-style dashboard, sidebar navigation, sample overview metrics, revenue chart, destinations, bookings, and demo views for enquiries, customers, quotations, operations, finance and management.

## Run locally

1. Install Node.js (LTS).
2. Extract this ZIP and open the extracted folder in a terminal.
3. Run:

   ```bash
   npm install
   npm run dev
   ```

4. Open the local URL printed by Vite (usually http://localhost:5173).

## Build for deployment

```bash
npm run build
```

Upload the generated `dist/` folder to static hosting, or connect this repository to Cloudflare Pages / Netlify with build command `npm run build` and output directory `dist`.

## GitHub upload

Create a new GitHub repository, extract this ZIP, then upload the files and folders inside `wayfare-github` (not the ZIP itself). Alternatively, use Git:

```bash
git init
git add .
git commit -m "Add Wayfare travel CRM demo frontend"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## Important notes

- This is a frontend demo with sample data. Form submissions and assistant actions show demo notifications only.
- Authentication, live database storage, email/WhatsApp sending, payment processing, and multi-user permissions are not connected. Those require a backend and secure API integration.
- Replace sample data and branding with your approved production content before launch.
