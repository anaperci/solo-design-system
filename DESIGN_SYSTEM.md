# Solo — Design System

> Fonte de verdade visual do **Solo**, um infoproduto de viagem e aventura solo.
> Conceito da marca: **jornada e ascensão individual** — o logo é uma serpente que sobe
> formando o "S", com uma seta/pico apontando pro topo. A linguagem mistura o **navy
> profundo** (céu noturno, profundidade), o **verde mint elétrico** (energia, partida,
> "go") e o **creme quente** (luz, papel, acolhimento).

Este documento é a referência para construir qualquer tela do Solo com consistência.
Os valores vêm de [`tokens/tokens.css`](tokens/tokens.css) — **sempre use as variáveis
semânticas**, nunca cole hex solto.

---

## 1. Princípios

1. **Navy é a base, mint é a faísca.** O verde nunca cobre grandes áreas — ele aparece
   em CTAs, destaques, ícones de progresso e detalhes. Fundo dominante é navy (escuro)
   ou creme/branco (claro).
2. **Aventura, não corporativo.** Cantos arredondados generosos, tipografia geométrica,
   fotografia de natureza com overlay navy. Evite cinza burocrático e cantos retos.
3. **Contraste alto e respirável.** Muito espaço em branco/creme, títulos grandes em
   Stack Sans, texto confortável em Google Sans Flex.
4. **Um acento só.** Mint é o único acento cromático. Não introduza laranja, rosa, etc.
   — exceto cores de status (sucesso/alerta/erro/info).

---

## 2. Cores

### Marca
| Token | Hex | Uso |
|-------|-----|-----|
| Ink `--solo-ink-900` | `#0A192F` | cor base — fundos escuros, texto no claro |
| Mint `--solo-mint-500` | `#00DF95` | acento — CTA, destaque, progresso |
| Cream `--solo-cream-100` | `#FBFBED` | fundo claro quente, texto no escuro |

### Escalas (primitivas — não usar direto na UI)
- **Ink** `50→950`: navy do `#EFF2F6` ao `#060F1E`.
- **Mint** `50→950`: verde do `#E9FDF5` ao `#00301F`.
- **Cream** `50→400` e **Gray** `50→900` (cinza frio p/ bordas e texto secundário).

### Tokens semânticos (USE ESTES)
| Token | Claro | Escuro |
|-------|-------|--------|
| `--background` | creme `#FBFBED` | navy `#0A192F` |
| `--foreground` | navy | creme |
| `--card` | branco | ink-800 |
| `--primary` | navy | **mint** |
| `--accent` | mint | mint |
| `--muted-foreground` | gray-500 | ink-300 |
| `--border` | gray-200 | ink-700 |
| `--ring` | mint | mint |

> No **tema escuro** o botão sólido principal (`--primary`) vira **mint sobre navy** —
> é o visual "hero" da marca (capa, ícone do app). No **tema claro** o sólido principal
> é **navy sobre creme**, e o mint fica para o CTA de maior energia.

### Status
`--success #00BF7E` · `--warning #F5A524` · `--danger #E5484D` · `--info #4D8DF6`

### Acessibilidade
- Navy `#0A192F` sobre creme `#FBFBED` → contraste ~15:1 (AAA).
- Texto sobre **mint**: use **navy**, nunca branco (mint é claro demais p/ texto branco).
- Mint como cor de texto só em fundo navy escuro (`ink-800/900`).

---

## 3. Tipografia

| Papel | Família | Pesos |
|-------|---------|-------|
| Display / títulos | **Stack Sans Headline** (`--font-display`) | 200–700 (variável) |
| Corpo / UI | **Google Sans Flex** (`--font-body`) | 400 / 500 / 600 / 700 |
| Mono / dados | system mono (`--font-mono`) | 400 |

**Regras**
- Títulos (`h1`–`h3`) em Stack Sans, peso 600–700, `letter-spacing: -0.02em`,
  `line-height: 1.1`. Pode usar caixa alta em rótulos curtos.
- Corpo em Google Sans Flex 400, `line-height: 1.5–1.7`.
- Não use Stack Sans em texto corrido (é display).

**Escala** (major third 1.25): `--text-xs 12` · `sm 14` · `base 16` · `lg 18` ·
`xl 20` · `2xl 24` · `3xl 30` · `4xl 40` · `5xl 52` · `6xl 72`.

Exemplo:
```css
.h1 { font-family: var(--font-display); font-size: var(--text-6xl);
      font-weight: 700; line-height: 1.1; letter-spacing: -0.02em; }
.body { font-family: var(--font-body); font-size: var(--text-base);
        line-height: 1.6; color: var(--foreground); }
```

---

## 4. Espaçamento, raio e sombra

- **Espaçamento**: base 4px. Tokens `--space-1..32`. Ritmo de seção: `--space-24` (96px)
  entre blocos grandes; `--space-6` (24px) padding interno de card.
- **Raio**: marca arredondada. Padrão de card/input = `--radius-md` (14px). Botões =
  `--radius-md` ou `--radius-full` (pílula). Modais/heros = `--radius-xl` (28px).
- **Sombra**: sutil e azulada (`--shadow-sm/md/lg`). Para CTA mint use `--shadow-glow`
  (halo verde) com moderação.

---

## 5. Componentes base

### Botões
| Variante | Fundo | Texto | Quando |
|----------|-------|-------|--------|
| **Primary** | `--primary` | `--primary-foreground` | ação principal |
| **Accent / CTA** | `--accent` (mint) | navy | conversão, "começar jornada" |
| **Secondary** | `--secondary` | `--secondary-foreground` | ação secundária |
| **Ghost** | transparente | `--foreground` | terciária, toolbars |
| **Outline** | transparente + `1px --border` | `--foreground` | alternativa leve |

- Altura padrão 44px (`--space-11`≈ usar `2.75rem`), padding `0 --space-6`.
- Raio `--radius-md` (ou `--radius-full` para CTAs de marketing).
- Transição `--duration-fast var(--ease-standard)`; hover escurece/clareia 1 passo de escala.
- CTA mint pode ganhar `box-shadow: var(--shadow-glow)` no hover.

```html
<button class="btn btn-accent">Começar minha jornada</button>
```
```css
.btn { font-family: var(--font-body); font-weight: 600; font-size: var(--text-base);
       height: 2.75rem; padding: 0 var(--space-6); border-radius: var(--radius-md);
       border: 0; cursor: pointer; transition: all var(--duration-fast) var(--ease-standard); }
.btn-accent { background: var(--accent); color: var(--accent-foreground); }
.btn-accent:hover { background: var(--solo-mint-400); box-shadow: var(--shadow-glow); }
.btn-primary { background: var(--primary); color: var(--primary-foreground); }
```

### Card
Fundo `--card`, borda `1px --border`, raio `--radius-md`, padding `--space-6`,
sombra `--shadow-sm` (hover → `--shadow-md`).

### Input
Altura 44px, borda `1px --input`, raio `--radius-md`, foco → `outline: 2px --ring`
(mint) com `outline-offset: 2px`. Placeholder em `--muted-foreground`.

### Badge / Tag
Pílula `--radius-full`, `--text-xs` peso 600, padding `2px 10px`.
Variantes: neutra (`--muted`/`--muted-foreground`), mint (`--solo-mint-100` + `--solo-mint-700`),
status.

### Navbar
- **Claro**: fundo creme/branco, logo navy (`solo-wordmark-ink.png`), borda inferior `--border`.
- **Escuro**: fundo navy, logo creme (`solo-wordmark-cream.png`).
- Link ativo sublinhado/realçado em mint.

### Seção hero (marketing)
Fundo navy ou foto de natureza com overlay `rgba(10,25,47,0.55)`, logo/título em creme,
CTA mint. É a assinatura visual do infoproduto.

---

## 6. Logo

| Arquivo | Quando usar |
|---------|-------------|
| `assets/logos/solo-wordmark-ink.png` | wordmark navy — fundos claros/creme |
| `assets/logos/solo-wordmark-cream.png` | wordmark creme — fundos escuros/navy/foto |
| `assets/logos/solo-icon-dark.png` | ícone 1080² creme sobre navy — avatar/app escuro |
| `assets/logos/solo-icon-light.png` | ícone 1080² navy sobre creme — avatar/app claro |

Área de respiro mínima ao redor do logo = altura do "o". Nunca recolorir fora da paleta
(navy ou creme), não distorcer, não aplicar sombra dura.

---

## 7. Fotografia

Natureza épica e solitária: montanhas, ruínas, rios, trilhas (Patagônia, Machu Picchu,
Acrópole). Sempre com **overlay navy** translúcido quando houver texto/logo por cima,
garantindo contraste. Tom aspiracional, luz natural, nada de stock corporativo.

---

## 8. Como consumir

**HTML/CSS puro**
```html
<link rel="stylesheet" href="fonts/fonts.css">
<link rel="stylesheet" href="tokens/tokens.css">
```

**Tailwind v4** (`app.css`)
```css
@import "tailwindcss";
@import "../fonts/fonts.css";
@import "../tokens/tokens.css";
@import "../tokens/tailwind.css";
```
Habilita `bg-background text-foreground`, `bg-primary`, `text-accent`,
`font-display`, `rounded-md`, `shadow-glow`, escalas `bg-ink-900` / `text-mint-500`.

**Tema escuro**: `<html data-theme="dark">` (ou em qualquer container).

Veja [`preview/index.html`](preview/index.html) para a referência viva renderizada.
