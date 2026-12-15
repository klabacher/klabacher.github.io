# Clínica Vitta — demo conceitual (landing page trilíngue)

Demo de portfólio de uma landing page para clínica de nutrição, criada por
[João Klabacher](https://klabacher.github.io/) como peça de vitrine para
serviços de criação de sites (Fiverr). URL prevista de publicação:
<https://klabacher.github.io/demofiverr-clinica/>

> **Clínica fictícia.** Nome, equipe, preços, depoimentos, estatísticas,
> endereço e contatos são inventados para fins de demonstração. Nenhum dado
> aqui representa uma empresa ou profissional real. O botão de WhatsApp
> aponta para um número fictício (`5500000000000`, marcado com `TODO` no
> código).

## Stack

- HTML + CSS + JavaScript vanilla, **página única** (`index.html`), sem build
- Única dependência externa: Google Fonts (Sora + Inter)
- Ilustrações e ícones 100% em SVG inline autoral (sem imagens, sem emoji)
- SEO: title/meta por idioma, canonical, Open Graph/Twitter Cards,
  JSON-LD `MedicalClinic` (declarado fictício), favicon SVG inline
- Acessibilidade: semântica, `h1` único, foco visível, contraste AA,
  `prefers-reduced-motion`, menu mobile, seletor de idioma com
  `aria-pressed`/`aria-label`

## Como rodar

Abra o `index.html` direto no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Internacionalização (EN / ES / PT-BR)

- Seletor `EN | ES | PT` no header, troca instantânea sem recarregar
- Todos os textos vivem no dicionário `I18N` dentro do `<script>` e são
  aplicados via atributos `data-i18n` (e `data-i18n-aria` para `aria-label`)
- Detecção inicial por `navigator.language` (`pt → pt`, `es → es`, senão `en`)
- Escolha persistida em `localStorage` na chave `demo-clinica-lang`
- `<html lang>`, `<title>`, meta description e `og:locale` acompanham o idioma
- Preços permanecem em R$ nos três idiomas (clínica brasileira fictícia)
- Para adicionar um texto: crie a chave nos três idiomas e use
  `data-i18n="sua.chave"` no elemento

## Estrutura da página

Hero com CTA de WhatsApp → estatísticas → marquee de especialidades →
serviços (6) → método em 3 passos → equipe (monogramas, sem fotos) →
planos com destaque no intermediário → depoimentos → FAQ
(`details`/`summary`) → CTA final + contato. Botão flutuante de WhatsApp e
barra de CTA fixa no mobile.

## Licença de uso

Código disponibilizado como **demo de portfólio**: pode ser estudado e
usado como referência. Não reutilize a marca fictícia "Clínica Vitta", os
textos ou os dados inventados como se fossem de um negócio real. Para um
site sob medida, fale com o autor: <https://klabacher.github.io/>
