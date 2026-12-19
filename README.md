# Barbearia Navalha de Ouro — site de demonstração

Site institucional de uma página para uma barbearia **fictícia**, feito como peça de portfólio.

![Versão para computador](prints/computador.png)

## Proposta e documentação

- [Slide de proposta (PDF)](propostas/slide-proposta.pdf): resumo de uma página para apresentar ao cliente.
- [Documento "como funciona" (PDF)](propostas/documento-como-funciona.pdf): explicação detalhada do que o projeto faz, como funciona e o que o cliente precisa fornecer.

## O que tem

- Página única com foto de abertura, tabela de preços (com o combo "Corte + barba" em destaque, economia de R$ 10), galeria, horários com selo "Aberto agora" / "Fechado agora" e contato.
- O selo é calculado no navegador a partir da tabela de horários, sempre no fuso de Brasília (America/Sao_Paulo), e o dia atual fica destacado.
- Mapa apenas ilustrativo (o endereço é fictício) e botão fixo de WhatsApp no celular.
- Botão "Chamar no WhatsApp" que abre a conversa com mensagem pronta (no modo demonstração, só mostra um aviso).
- Layout responsivo (celular e computador) sem framework: HTML e CSS puros, com um pouco de JavaScript.
- Carrega rápido: um único arquivo HTML, imagens em WebP (cada uma com menos de 200 KB, as da galeria carregam sob demanda) e só duas fontes do Google Fonts (Oswald e Libre Franklin).
- Hospedagem gratuita (GitHub Pages ou Cloudflare Pages).

## Como adaptar para um negócio real

No fim do `index.html`, preencha o número do WhatsApp (55 + DDD + número, só dígitos):

```js
const WHATSAPP = "5531999999999";
const MENSAGEM = "Olá! Quero agendar um horário.";
```

Depois, troque textos, preços, horários e endereço, e remova a faixa "Site de demonstração".

## Prints

| Computador | Celular |
|---|---|
| ![Computador](prints/computador.png) | ![Celular](prints/celular.png) |

## Créditos das fotos

Todas são de banco de imagens gratuito, com licença do Pexels (uso comercial permitido, sem obrigação de atribuição; os créditos ficam aqui por cortesia). **Não são trabalhos desta barbearia, que é fictícia.**

| Arquivo | Foto | Autor | Licença |
|---|---|---|---|
| `img/hero.webp` | [Vintage Barber Shop Interior with Classic Chairs](https://www.pexels.com/photo/vintage-barber-shop-interior-with-classic-chairs-37764947/) | wal_ 172619 | Pexels (gratuita) |
| `img/galeria-1.webp` | [Man Getting a Beard Cut](https://www.pexels.com/photo/man-getting-a-beard-cut-3998417/) | cottonbro studio | Pexels (gratuita) |
| `img/galeria-2.webp` | [Close-up of a Man Getting a Haircut at a Barbershop](https://www.pexels.com/photo/close-up-of-a-man-getting-a-haircut-at-a-barbershop-19050581/) | Rahib Hamidov | Pexels (gratuita) |
| `img/galeria-3.webp` | [Empty Seats in Barbershop](https://www.pexels.com/photo/empty-seats-in-barbershop-19664872/) | Kawê Rodrigues | Pexels (gratuita) |
| `img/galeria-4.webp` | [Close up of Shaving Beard](https://www.pexels.com/photo/close-up-of-shaving-beard-7447140/) | Gustavo Fring | Pexels (gratuita) |
| `img/galeria-5.webp` | [Man Having a Haircut](https://www.pexels.com/photo/man-having-a-haircut-4351726/) | Maksim Goncharenok | Pexels (gratuita) |
| `img/galeria-6.webp` | [Black Leather Barber Chair in Room](https://www.pexels.com/photo/black-leather-barber-chair-in-room-3993296/) | cottonbro studio | Pexels (gratuita) |

Licença: <https://www.pexels.com/license/>. As imagens foram recortadas e comprimidas.

---

Negócio, preços, endereço e fotos ilustrativas: nada aqui é de uma barbearia real.
