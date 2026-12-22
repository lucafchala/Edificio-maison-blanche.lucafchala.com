# Edifício Maison Blanche

Página de apresentação do Edifício Maison Blanche (Alameda Itu, Jardins, São Paulo): o prédio, as áreas comuns, a infraestrutura, a localização e o contato.

O Cloudflare Pages já publica cada push (projeto `edificio-maison-blanche-lucafchala-com`, com prévia por branch em `*.pages.dev`). O domínio previsto, `maison-blanche.lucafchala.com`, **ainda não tem DNS**.

## Como é feito

Um site estático de uma página só, sem framework, sem build e sem JavaScript:

```
.
├── index.html     # a página inteira (pt-BR): topo com a fachada, sobre, áreas comuns, infraestrutura, localização, contato
├── style.css      # estilos; cores e fontes nas variáveis de :root (--cream, --gold, --serif, --sans…)
├── favicon.svg
└── img/           # fotos da fachada e das áreas comuns (as da galeria usam loading="lazy")
```

- **Fontes:** Cormorant Garamond (títulos) e Inter (texto), hoje carregadas do Google Fonts. O resto do ecossistema lucafchala.com serve as fontes de `/fonts/` (ver o portal_radio, por exemplo); trazer para cá tiraria a chamada ao Google.
- **Mapa:** a seção "Localização" tem um mapa do Google embutido (`iframe`, carrega só ao chegar perto) e um link que abre o Google Maps numa aba nova.

## Rodar localmente

Abra o `index.html` no navegador, ou sirva a pasta com qualquer servidor estático (por exemplo, `python3 -m http.server`).

## Para publicar

O projeto do Cloudflare Pages já existe. Faltam o domínio personalizado `maison-blanche.lucafchala.com` no projeto (o que cria o DNS) e um `_headers` com a mesma CSP dos outros sites do ecossistema.
