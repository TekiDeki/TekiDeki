# Template - nouă aplicație în ecosistemul TekiDeki / freeHTML.dev

Fiecare aplicație nouă urmează acest șablon, identic cu cele 34 de unelte existente.

---

## 1. Structura reposului dedicat

`TekiDeki/<Nume-Aplicatie>/`

```
├── index.html          # Single-file HTML/JS (markup + CSS + JS împreună)
├── README.md           # Descriere, utilizare, caracteristici, licență
├── LICENSE             # Apache-2.0
└── .github/
    └── FUNDING.yml     # custom: ['https://paypal.me/TekiDeki']
```

### Fișiere obligatorii

| Fișier | Scop |
|---|---|
| `index.html` | Aplicația completă, single-file, zero dependențe externe |
| `README.md` | Descriere, cum se folosește, listă de caracteristici, coeficienți (dacă e cazul) |
| `LICENSE` | Apache-2.0 (fix, fără modificări) |
| `.github/FUNDING.yml` | `custom: ['https://paypal.me/TekiDeki']` - activează butonul "Sponsor" pe GitHub |

---

## 2. GitHub Pages

Fiecare repo dedicat are GitHub Pages activat:

- **Sursa:** branch `main`, path `/`
- **URL:** `https://tekideki.github.io/<Nume-Aplicatie>/`

Butonul "Open" din cardul de pe `freehtml.dev` pointează către această adresă.

---

## 3. Înregistrarea în hubul principal (`TekiDeki/TekiDeki`)

### 3.1 `tools.json`

Adaugă o intrare nouă în array-ul `tools`:

```json
{
  "slug": "nume-app",
  "name": "Nume Aplicație",
  "url": "https://tekideki.github.io/Nume-Aplicatie/",
  "repo": "https://github.com/TekiDeki/Nume-Aplicatie",
  "path": "/nume-app",
  "tags": ["categorie"],
  "hue": "#rrggbb",
  "glyph": "🔹",
  "tag": {
    "key": "nume-app.tag",
    "text": "Descriere scurtă."
  },
  "desc": {
    "key": "nume-app.desc",
    "text": "Descriere lungă, explicație de ce face aplicația."
  },
  "features": [
    { "text": "Feature 1" },
    { "key": "nume-app.f2", "text": "Feature 2" },
    { "text": "offline, single file" }
  ],
  "size": {
    "text": "XX KB"
  }
}
```

**Câmpuri obligatorii:**
- `slug` - lowercase, alfanumeric, cratimă (ex. `nume-app`)
- `name` - titlu afișat în card
- `url` - adresa GitHub Pages (`https://tekideki.github.io/Nume-Aplicatie/`)
- `repo` - adresa reposului (`https://github.com/TekiDeki/Nume-Aplicatie`)
- `path` - shortcut scurt (`/nume-app`)
- `tags` - lista de etichete (ex. `["dev", "promo"]`, `["finance", "rs"]`)
- `hue` - culoare accent în format `#rrggbb`
- `glyph` - emoji sau SVG inline
- `tag`, `desc`, `features`, `size` - conținutul cardului

### 3.2 `site/_redirects`

Adaugă regulile de redirect pentru shortcut:

```
/nume-app   https://tekideki.github.io/Nume-Aplicatie/   302
/nume-app/  https://tekideki.github.io/Nume-Aplicatie/   302
```

Ambele forme (cu și fără slash final) sunt obligatorii.

### 3.3 `site/index.html`

Rulă:

```
python3 scripts/build-tools.py --write
```

Acesta regeneră blocul de carduri din `tools.json` direct în `site/index.html`. Nu edita manual cardurile în HTML.

Verifică:

```
python3 scripts/build-tools.py --check
```

Trebuie să afișe: `--check ok: N carduri, pagina si registrul spun acelasi lucru`

### 3.4 Chei de traducere (i18n)

Adaugă cheile în `window.I18N` din `site/index.html` pentru cele 4 limbi (`en`, `ro`, `sr-latn`, `sr-cyr`):

- `nume-app.tag`
- `nume-app.desc`
- `nume-app.f2`, `nume-app.f3`, etc. (fiecare cheie din `features` care are `key`)

Exemplu (limba română):

```js
"ro": {
  ...
  "nume-app.tag": "Descriere scurtă în română.",
  "nume-app.desc": "Descriere lungă în română.",
  "nume-app.f2": "Feature 2 în română",
  ...
}
```

Textul de rezerva (`en`) din `tools.json` trebuie să fie identic cu `i18n.en` - altfel testul `tools-registry.cjs` eșuează.

---

## 4. Regulile de design (R1–R48)

- **Single file:** totul în `index.html` - markup, CSS, JavaScript împreună
- **Zero dependențe:** nicio bibliotecă externă, niciun CDN
- **Dark theme** default, cu opțiune de comutare la light
- **Accent culoare proprie** (`--hue` în card, din `tools.json`)
- **Offline ready:** funcționează fără conexiune după prima deschidere
- **Fără telemetrie, fără cookie-uri, fără conturi**
- **Fără cratime lungă (U+2014):** folosește `-` (hyphen) în tot textul vizibil. Înlocuiește `-` cu `-` oriunde apare. Testul `unit-atlas.cjs` verifică asta (regula R31).
- **Link sponsor:** `https://paypal.me/TekiDeki` în footer (`foot.support`) + `FUNDING.yml` în repo
- **Dimensiune reală:** `size.text` reflectă dimensiunea efectivă a `index.html`

---

## 5. CI - testele care trebuie să treacă

Rulă local înainte de push:

```
node tests/tools-registry.cjs     # verifică sincronizarea tools.json <-> index.html
node tests/redirects.cjs          # verifică redirecturile (fără bucluri, surse unice)
node tests/unit-atlas.cjs         # test complet cu Playwright (hub, shortcuts, cache, offline)
python3 scripts/build-tools.py --check  # verifică că pagina e generată din registru
```

Toate trebuie să raporteze `0 esuate`.

---

## 6. Nume de repo

Format: `TekiDeki/<Nume-Aplicatie>`

- `kebab-case` (lowercase, cratimă ca separator)
- Descriptiv, în limba română sau engleză
- Exemplu: `Promo-Package-Auditor`, `Salariu-Brut-Neto-RS`, `Unit-Converter`

---

## 7. Exemplu complet

Vezi uneltele existente în `tools.json` ca model:

- `convert` - Unit Atlas · Unit Converter
- `promo-audit` - Promo-Package-Auditor
- `salar-rs` - Salariu Brut-Neto RS 2026

Fiecare are `slug`, `path`, `hue`, `glyph`, și cele 4 limbi de traducere în `window.I18N`.

---

## 8. Checklist înainte de push

- [ ] Repo dedicat creat pe GitHub (`TekiDeki/<Nume-Aplicatie>`)
- [ ] `index.html`, `README.md`, `LICENSE`, `.github/FUNDING.yml` în repo dedicat
- [ ] GitHub Pages activat (branch `main`, path `/`)
- [ ] Entradă în `tools.json` cu toate câmpurile obligatorii
- [ ] Redirecturi în `site/_redirects` (ambele forme cu/fără slash)
- [ ] `python3 scripts/build-tools.py --write` rulat
- [ ] `python3 scripts/build-tools.py --check` trece
- [ ] Chei i18n adăugate în `site/index.html` pentru cele 4 limbi
- [ ] `node tests/tools-registry.cjs` trece
- [ ] `node tests/redirects.cjs` trece
- [ ] `node tests/unit-atlas.cjs` trece (PASS)
- [ ] Push pe `origin/main` în `TekiDeki/TekiDeki`
