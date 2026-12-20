# Checkout, upsell e downsell (Instituto Formare)

Lido automaticamente pelo Claude Code.

- Falar com o José sempre em português simples. Mostrar antes de publicar mudanças grandes.
- Este repositório guarda só as páginas **depois** da landing: `pedido/` (checkout com cara de página de venda), `upsell/` e `downsell/`, uma subpasta por produto (`upsell/servidor-4-0/`). Landing pages ficam em outro repositório (`landing-servidor-4-0`).
- Publica sozinha: push na `main` → GitHub Actions avisa a Hostinger (pasta `checkout`). Endereço base: https://land.institutoformare.com.br/checkout/
- Repositório **público** (a Hostinger baixa sem chave): nunca colocar senha, token ou dado de cliente.
- Para fazer qualquer uma dessas páginas, usar a skill `checkout-upsell-formare`.
- Cada página é independente (`index.html` + `img/` própria), sem caminhos `../` para fora da pasta dela.
- Upsell e downsell: `noindex`, Pixel só com PageView, botão da Kiwify colado sem mudar IDs nem atributos (só a aparência via CSS). Método e moldes na skill `checkout-upsell-formare`.
- Pix: quem pagou por Pix recebe um novo QR Code ao aceitar o upsell (não é 1 clique). Confirmado na ajuda da Kiwify em 04/12/2026.
- Ao mudar o endereço de uma página de obrigado/upsell, o endereço novo tem que ser trocado na Kiwify; a página antiga vira desvio (301) para a nova, nunca apagada sem desvio.
