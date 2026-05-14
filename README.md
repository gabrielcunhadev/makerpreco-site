# Maker Preço 3D — Site estático

Este diretório contém um site **100% estático** (HTML/CSS) para a landing page do app e a rota `/privacy-policy`.

## Estrutura

- `index.html` — Landing page
- `privacy-policy/index.html` — Política de Privacidade (rota `/privacy-policy/`)
- `assets/styles.css` — Estilos
- `assets/icon.svg` — Ícone/Logo + favicon

## Importante (deploy em subdiretório)

Os links e assets foram feitos com **caminhos relativos** (ex.: `assets/styles.css`, `privacy-policy/`).

Isso permite servir o site tanto em:

- Subdomínio: `https://makerpreco.vaibecode.com.br/`
- Subpath: `https://vaibecode.com.br/makerpreco/`

## Rodar localmente

```bash
cd site
python3 -m http.server 8000
```

Abra:

- `http://localhost:8000/`
- `http://localhost:8000/privacy-policy/`

