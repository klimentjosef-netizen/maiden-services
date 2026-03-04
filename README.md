# Maiden Services — Web

Prémiový web pro účetní a finanční společnost Maiden Services.

## Struktura projektu

```
maiden-services/
├── index.html          # Hlavní stránka
├── css/
│   └── style.css       # Styly
├── js/
│   └── main.js         # JavaScript
├── img/                # Obrázky (doplnit vlastní)
├── vercel.json         # Vercel konfigurace
├── package.json
└── .gitignore
```

## Deploy na Vercel

### Varianta 1: Přes GitHub

1. Nahraj projekt do GitHub repozitáře:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/tvuj-ucet/maiden-services.git
   git push -u origin main
   ```

2. Jdi na [vercel.com](https://vercel.com), přihlas se a klikni **"New Project"**

3. Importuj repozitář z GitHubu — Vercel automaticky detekuje nastavení

4. Klikni **Deploy** — hotovo!

### Varianta 2: Přes Vercel CLI

```bash
npm i -g vercel
vercel
```

Odpověz na otázky v CLI a web se nasadí.

## Lokální vývoj

```bash
npx serve .
```

Web poběží na `http://localhost:3000`.

## Co doplnit

- [ ] Vlastní logo (nahradit `M` ikonu v navigaci)
- [ ] Obrázky do sekce "O nás" (`img/` složka)
- [ ] Skutečné reference klientů
- [ ] IČO a reálné kontaktní údaje
- [ ] Napojení kontaktního formuláře (Formspree, Netlify Forms, vlastní API)
- [ ] Favicon (nahradit emoji favicon za vlastní)
- [ ] Open Graph meta tagy pro sociální sítě
