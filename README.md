# Brasoftec Fonts

CDN self-hosted de fontes da Brasoftec, publicado no Azure Static Web Apps em:

```text
https://fonts.brasoftec.com.br
```

O objetivo deste projeto é servir fontes usadas pelos sites da Brasoftec sem depender de Google Fonts no navegador do visitante.

## Fontes Disponiveis

| Fonte | CSS |
| --- | --- |
| Brasoftec-Sans | `https://fonts.brasoftec.com.br/fonts/brasoftec-sans/brasoftec-sans.css` |
| Instrument Sans | `https://fonts.brasoftec.com.br/fonts/instrument-sans/instrument-sans.css` |
| Pliant | `https://fonts.brasoftec.com.br/fonts/pliant/pliant.css` |
| Oswald | `https://fonts.brasoftec.com.br/fonts/oswald/oswald.css` |
| Rubik | `https://fonts.brasoftec.com.br/fonts/rubik/rubik.css` |
| DM Sans | `https://fonts.brasoftec.com.br/fonts/dm-sans/dm-sans.css` |
| Inter | `https://fonts.brasoftec.com.br/fonts/inter/inter.css` |

## Como Usar

Adicione a fonte desejada no `<head>` do site:

```html
<link rel="stylesheet" href="https://fonts.brasoftec.com.br/fonts/pliant/pliant.css" />
```

Depois use a familia normalmente no CSS:

```css
body {
  font-family: "Pliant", system-ui, sans-serif;
}
```

Para Brasoftec-Sans:

```html
<link rel="stylesheet" href="https://fonts.brasoftec.com.br/fonts/brasoftec-sans/brasoftec-sans.css" />
```

```css
body {
  font-family: "Brasoftec-Sans", system-ui, sans-serif;
}
```

Para Instrument Sans:

```html
<link rel="stylesheet" href="https://fonts.brasoftec.com.br/fonts/instrument-sans/instrument-sans.css" />
```

```css
body {
  font-family: "Instrument Sans", system-ui, sans-serif;
}
```

A DM Sans é variável (pesos 100 a 1000). O arquivo latino inclui os acentos do português. A licença OFL acompanha o WOFF2 em `fonts/dm-sans/`. O Amor que Volta carrega esse WOFF2 diretamente pelo CDN.

## Content Security Policy

Se o site usa CSP, libere o dominio do CDN em `style-src` e `font-src`:

```text
style-src 'self' https://fonts.brasoftec.com.br 'unsafe-inline';
font-src 'self' https://fonts.brasoftec.com.br data:;
```

## Estrutura

```text
brasoftec-fonts/
├── fonts/
│   ├── brasoftec-sans/
│   ├── instrument-sans/
│   ├── dm-sans/
│   ├── inter/
│   ├── oswald/
│   ├── pliant/
│   └── rubik/
├── index.html
└── staticwebapp.config.json
```

## Cache e CORS

O `staticwebapp.config.json` configura:

- `Access-Control-Allow-Origin: *`
- `Cache-Control: public, max-age=31536000, immutable`
- MIME type `.woff2` como `font/woff2`

Isso permite usar as fontes em qualquer site da Brasoftec com bom cache de navegador.

## Deploy Manual

Este projeto foi publicado no Azure Static Web Apps `brasoftec-fonts`.

Com Azure CLI autenticado:

```powershell
$token = az staticwebapp secrets list --name brasoftec-fonts --resource-group font-cdn-rg --query properties.apiKey -o tsv
$env:SWA_CLI_DEPLOYMENT_TOKEN = $token
npx @azure/static-web-apps-cli deploy .\brasoftec-fonts --swa-config-location .\brasoftec-fonts --deployment-token $env:SWA_CLI_DEPLOYMENT_TOKEN --env production
```

## DNS

O dominio `fonts.brasoftec.com.br` aponta via CNAME para o hostname padrao do Azure Static Web Apps.
