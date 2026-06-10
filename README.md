<p align="center">
  <img src="assets/logos/solo-icon-dark.png" alt="Solo" width="120" />
</p>

<h1 align="center">Solo — Design System</h1>

<p align="center">
  Fonte de verdade visual do <strong>Solo</strong>, infoproduto de viagem e aventura solo.<br/>
  Navy profundo · Mint elétrico · Creme quente.
</p>

---

## O que tem aqui

```
solo-design-system/
├── DESIGN_SYSTEM.md      ← guia canônico (leia primeiro)
├── tokens/
│   ├── tokens.css        ← variáveis CSS (source of truth: cor, tipo, espaço, raio, sombra)
│   ├── tailwind.css      ← mapeamento @theme p/ Tailwind v4
│   └── tokens.json       ← tokens em JSON (consumo por ferramentas)
├── fonts/
│   ├── fonts.css         ← @font-face (Stack Sans Headline + Google Sans Flex)
│   └── *.ttf + *-OFL.txt ← fontes open source (licença OFL incluída)
├── assets/logos/         ← wordmark e ícone (navy/creme)
└── preview/index.html    ← showcase vivo do sistema
```

## Paleta

| | Hex | |
|---|---|---|
| **Ink** | `#0A192F` | base — fundos escuros / texto |
| **Mint** | `#00DF95` | acento — CTA / destaque |
| **Cream** | `#FBFBED` | fundo claro quente / texto no escuro |

## Tipografia

- **Stack Sans Headline** — títulos (variável 200–700)
- **Google Sans Flex** — corpo / UI (400–700)

Ambas sob licença **OFL** (open source), embarcadas no repo.

## Uso rápido

```html
<link rel="stylesheet" href="fonts/fonts.css">
<link rel="stylesheet" href="tokens/tokens.css">
```

Tailwind v4:
```css
@import "tailwindcss";
@import "../fonts/fonts.css";
@import "../tokens/tokens.css";
@import "../tokens/tailwind.css";
```

Tema escuro (visual "hero" da marca): `<html data-theme="dark">`.

Abra [`preview/index.html`](preview/index.html) no navegador para ver tudo renderizado.

## Licença

- Código e tokens: **MIT** (ver [LICENSE](LICENSE)).
- Fontes: **SIL Open Font License 1.1** (ver `fonts/*-OFL.txt`).
- Logo e marca **Solo** são propriedade do projeto — uso restrito ao produto.
