# GDPR Score Sardegna

Analisi automatizzata della conformità GDPR di 377 comuni sardi.

**Studio Cravero Consulting** — studiocravero.eu

## Deploy su Netlify

### Opzione A — Da GitHub (consigliata)

1. Crea un repository su GitHub (privato o pubblico)
2. Pusha questo progetto:
   ```bash
   cd gdpr-score-app
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/TUO-USERNAME/gdpr-score-sardegna.git
   git push -u origin main
   ```
3. Vai su [app.netlify.com](https://app.netlify.com)
4. Clicca "Add new site" → "Import an existing project"
5. Seleziona il repo GitHub
6. Netlify rileva automaticamente le impostazioni da `netlify.toml`
7. Clicca "Deploy site"

### Opzione B — Deploy manuale (drag & drop)

1. Installa dipendenze e builda:
   ```bash
   npm install
   npm run build
   ```
2. Vai su [app.netlify.com](https://app.netlify.com)
3. Trascina la cartella `dist/` nella pagina di deploy

### Dominio personalizzato

Dopo il deploy:
1. In Netlify vai su "Domain settings"
2. Clicca "Add custom domain"
3. Inserisci `gdprscore.studiocravero.eu` (o il dominio che preferisci)
4. Aggiungi il record DNS:
   - Tipo: `CNAME`
   - Nome: `gdprscore`
   - Valore: `tuo-sito.netlify.app`
5. Netlify genera automaticamente il certificato SSL

## Sviluppo locale

```bash
npm install
npm run dev
```

Apri `http://localhost:5173`

## Struttura

```
gdpr-score-app/
├── index.html          # Entry HTML con meta SEO
├── netlify.toml        # Config Netlify
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx        # Entry React
    └── App.jsx         # App completa con dati embedded
```
