# Barbearia Guga Barber (site de demonstração)

Site de demonstração não oficial para a barbearia **Guga Barber**, na QN 209, Loja 1 – Samambaia Norte, Brasília – DF.

> **Este site é de teste e será fechado automaticamente após 12 horas.**

- **Publicação prevista (UTC):** 2026-12-26T19:40:00Z (26/12, às 16h40 em Brasília)
- **Encerramento automático (UTC):** 2026-12-27T07:40:00Z
- **Encerramento em Brasília (UTC-3):** 27/12, às 04h40 (horário de Brasília)
- **Endereço:** https://miguelsamorim2011-svg.github.io/demo-barbearia-guga-barber/

## Como funciona o encerramento

1. **No navegador:** `assets/js/config.js` guarda o instante exato de encerramento (`expiresAt`). A contagem regressiva aparece na barra fixa do topo e no rodapé; ao chegar a zero, o site é substituído pela tela "Demonstração encerrada".
2. **No GitHub Pages:** o workflow `.github/workflows/encerrar.yml` roda em horários programados logo após o vencimento (com execuções de reforço) e publica a página `_encerramento/index.html` no lugar do site. Também pode ser disparado manualmente em **Actions → Encerrar demonstração → Run workflow**.
3. O workflow `.github/workflows/deploy.yml` publica o site a cada `push` na branch `main`.

## Estrutura

- `index.html` — página principal
- `assets/css/style.css` — estilos
- `assets/js/config.js` — data de encerramento e links
- `assets/js/main.js` — contagem regressiva, menu, acordeão, horários e revelações
- `assets/images/` — fotografias reais da barbearia (perfil público no Google Maps), mapa estático e capa para compartilhamento
- `_encerramento/index.html` — página exibida depois do encerramento
- `.github/workflows/` — publicação e encerramento automático

## Fontes e avisos

- Dados públicos do perfil no Google Maps (endereço, telefone, nota 5,0 com 167 avaliações, horários, acessibilidade e selo de acolhimento à comunidade LGBTQ+), consultados em 26/12/2026.
- Trechos de avaliações públicas do Google Maps, com opiniões e resultados individuais que podem variar. A menção a plano de assinatura (R$ 120 / cortes ilimitados) vem de uma avaliação pública e deve ser confirmada diretamente com a barbearia.
- Fotografias reais obtidas do perfil público da barbearia no Google Maps: equipe cortando na tesoura (topo e capa), salão com cadeiras e mural, mesa de sinuca, panorama do interior, fachada na QN 209, degradê, barba e detalhe de tesoura (P&B). Nenhuma imagem foi gerada por IA nem obtida de banco de imagens.
- O mapa estático é uma captura do mapa incorporado do Google Maps nas coordenadas da barbearia (Plus Code 4VCW+57 Samambaia Norte).
- O site é uma demonstração sem vínculo oficial e não substitui as informações da barbearia. `robots.txt` e a meta `noindex` impedem a indexação.
