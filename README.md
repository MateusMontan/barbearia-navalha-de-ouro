# Barbearia Navalha de Ouro — site de demonstração

Site institucional de uma página para uma barbearia **fictícia**, feito como peça de portfólio.

![Versão para computador](prints/computador.png)

## O que tem

- Página única com seções de serviços e preços, horários e contato.
- Botão "Chamar no WhatsApp" que abre a conversa com mensagem pronta (no modo demonstração, só mostra um aviso).
- Layout responsivo (celular e computador) sem framework: HTML e CSS puros, com um pouco de JavaScript.
- Carrega rápido: um único arquivo, sem imagens pesadas nem bibliotecas externas.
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

---

Negócio, preços e endereço são fictícios.
