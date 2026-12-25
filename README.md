# Checkout · Upsell · Downsell (Instituto Formare)

Páginas de venda que ficam **depois** da landing page: página de pedido (checkout), upsell (oferta logo após a compra) e downsell (oferta mais barata para quem recusou o upsell). Separado das landing pages de propósito.

## Pastas

| Pasta | O que vai nela | Exemplo de endereço |
|---|---|---|
| `pedido/<produto>/` | Página de pedido: o checkout com cara de página de venda, que leva ao pagamento da Kiwify | `land.institutoformare.com.br/checkout/pedido/<produto>/` |
| `upsell/<produto>/` | Página de obrigado com oferta de upsell (botão de 1 clique da Kiwify) | `land.institutoformare.com.br/checkout/upsell/servidor-4-0/` |
| `downsell/<produto>/` | Oferta para quem recusou o upsell | `land.institutoformare.com.br/checkout/downsell/<produto>/` |
| `obrigado/<nome>/` | Página de obrigado sem oferta: explica como acessar o que foi comprado | `land.institutoformare.com.br/checkout/obrigado/biblioteca/` |

Cada página é independente: `index.html` + a pasta `img/` dela.

## Páginas

- `upsell/servidor-4-0/`: upsell do Livro Digital. Oferta do Servidor 4.0 + 4 cartilhas por R$ 67 (link Kiwify `lgJhFhm`). Veio da pasta `upsell/` do repositório `landing-servidor-4-0`.
- `obrigado/biblioteca/`: obrigado genérica dos livros entregues pela Biblioteca Formare. Sem oferta; Meta Pixel só com PageView; fora do Google.

## Publicação

Automática: cada push na `main` avisa a Hostinger (GitHub Actions → `.github/workflows/publicar-hostinger.yml`), que baixa a versão nova na pasta `checkout` de `land.institutoformare.com.br`. Ligado em 20/12/2026.

O repositório é **público** de propósito: a chave de acesso da Hostinger já está presa ao `landing-servidor-4-0`, e repositório público a Hostinger baixa sem chave. Nunca colocar senha, token ou dado de cliente aqui.
