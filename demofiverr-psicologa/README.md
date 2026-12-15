# Demo — Dra. Marina Alves · Psicoterapia

Demo conceitual de portfólio de [João Klabacher](https://klabacher.github.io/): uma landing page
completa para uma psicóloga fictícia, feita para mostrar estrutura, design e fluxo de conversão
de um site real de psicoterapia (nicho de terapeutas/clínicas do Fiverr).

**URL planejada:** https://klabacher.github.io/demofiverr-psicologa/

> ⚠️ **Tudo aqui é fictício**: a profissional (Dra. Marina Alves), o CRP 06/000000, o endereço,
> os depoimentos, o e-mail e o telefone/WhatsApp (`5500000000000`) foram inventados para a
> demonstração. A própria página avisa isso numa faixa no topo e no rodapé, nos três idiomas.
> Num site real, depoimentos só entram com autorização expressa e nunca como promessa de resultado.

## Stack

- **Um único arquivo** `index.html` (~106 KB): HTML + CSS + JS inline, sem build, sem framework.
- Única dependência externa: Google Fonts (Fraunces + Inter).
- Ilustrações e ícones 100% em **SVG inline autoral** (consultório em arco no hero, selo circular
  giratório, divisores orgânicos, padrão de arcos, ícones desenhados) — zero imagens raster,
  zero emoji como ícone, nenhuma foto fingindo ser a profissional (monograma "Ma" no lugar).
- Hospedável em qualquer lugar estático (GitHub Pages, Netlify, arquivo solto).

## Como rodar

```bash
# qualquer servidor estático serve; ex.:
python3 -m http.server 8000
# abrir http://localhost:8000
```

Ou simplesmente abrir o `index.html` no navegador.

## Trilíngue (EN / ES / PT-BR)

- Seletor **EN | ES | PT** no header, com `aria-pressed` e `aria-label`.
- Dicionário i18n completo no próprio arquivo (141 chaves × 3 idiomas): todos os textos via
  `data-i18n` / `data-i18n-html` / `data-i18n-aria` / `data-i18n-ph`, incluindo `<title>`,
  meta description, textos dos botões de WhatsApp e a mensagem pré-preenchida.
- Persistência em `localStorage` (chave `demo-psicologa-lang`).
- Detecção inicial: `?lang=en|es|pt` na URL → preferência salva → `navigator.language`
  (pt → PT, es → ES, qualquer outro → EN).
- `<html lang>` atualizado (`pt-BR` / `en` / `es`) e `hreflang` apontando para as variantes `?lang=`.

## Conversão (o ponto da demo)

- Hero com CTA de WhatsApp + CTA secundário e oferta de primeira conversa gratuita de 20 min.
- Faixa de confiança inclinada (experiência, online/presencial, 1ª conversa grátis, sigilo).
- Sobre com credenciais, serviços em grade bento (6 áreas + tile de CTA), como funciona em
  3 passos com caminho tracejado, depoimentos, FAQ em `<details>` (6 perguntas, incl. crise/CVV 188).
- Seção de agendamento com horários e **mini-formulário de lead** (nome, tema, modalidade)
  que monta a mensagem e abre o WhatsApp já preenchido, no idioma atual.
- Botão flutuante de WhatsApp no desktop e barra CTA fixa no mobile.

## SEO e acessibilidade

- Title/meta description por idioma, canonical, Open Graph/Twitter, favicon SVG inline,
  JSON-LD `Psychologist` (fictício, comentado no código como demo).
- Semântica (`header/main/section/footer`, h1 único), skip link, foco visível, contraste AA,
  `prefers-reduced-motion`, menu mobile, mobile-first responsivo.
- Animações de entrada via `IntersectionObserver`, microinterações de hover, grão sutil via SVG.

## Para virar um site real (checklist)

1. Trocar `5500000000000` pelo WhatsApp real (constante `WA_NUMBER` no JS + links `wa.me` — há comentários `TODO`).
2. Substituir nome, CRP, endereço, horários, e-mail e textos pelos dados reais da profissional.
3. Depoimentos reais só com autorização expressa, sem promessa de resultado (ética do CFP).
4. Adicionar foto real (opcional) no lugar do monograma e imagem OG própria.
5. Remover a faixa/pílula de "demo conceitual" e o crédito, se o cliente preferir.

## Licença de uso

Código feito como peça de portfólio/demo. Pode ser estudado e adaptado como base para sites
reais de terapeutas; a identidade fictícia "Dra. Marina Alves" não deve ser usada como se fosse
uma profissional real.
