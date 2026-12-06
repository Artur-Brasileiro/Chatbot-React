# Chatbot com React e Gemini

O assistente virtual de uma cafeteria fictícia, a *Aroma Beans Coffee*. Ele responde em
português sobre o cardápio, os horários e o endereço, usando a IA do Google (Gemini).
E tem um truque a mais: **ele muda as cores do site quando você pede**, por exemplo
"deixa o fundo azul-escuro e o texto branco" ou "volta as cores originais".

**Ver no ar:** [artur-brasileiro.github.io/Chatbot-React](https://artur-brasileiro.github.io/Chatbot-React/)

## Como funciona

- **O que o robô sabe:** o arquivo `src/companyInfo.js` é um texto com tudo sobre a
  cafeteria. Ele vai escondido no começo de cada conversa, como uma "ficha" que a IA lê
  antes de responder.
- **Mudar as cores:** a mesma ficha ensina a IA a responder com um comando
  (`{"action": "change_color", ...}`) quando alguém pede outra cor. O site reconhece esse
  comando, troca as cores do fundo, do texto ou da seção "sobre" e responde "Pronto! As
  cores foram alteradas." Pedir para resetar volta tudo ao original.
- **A conversa:** o histórico vai inteiro a cada pergunta, então o robô lembra do que foi
  dito antes. Ao recarregar a página, a conversa recomeça.

## Como rodar

Precisa do [Node.js](https://nodejs.org/) instalado.

1. Crie uma chave gratuita no [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Copie o arquivo `.env.example` para `.env` e troque `SUA-CHAVE-AQUI` pela sua chave e
   `NOME-DO-MODELO` por um modelo Gemini disponível (a lista está no AI Studio).
3. No terminal, dentro da pasta do projeto:

```bash
npm install
npm run dev
```

4. Abra o endereço `localhost` que aparece no terminal.

> [!IMPORTANT]
> O `.env` fica só no seu computador: ele está no `.gitignore` e não vai para o GitHub.
> Num site publicado, qualquer chave usada pelo navegador fica visível para quem abrir o
> código da página. Para um site de verdade, a chamada à IA deve passar por um servidor
> seu, que guarda a chave.

Para publicar no GitHub Pages: `npm run deploy` (gera a versão final e envia para a branch
`gh-pages`).

## Estrutura

```
Chatbot-React/
├── src/
│   ├── App.jsx                 # a página, a conversa e a troca de cores
│   ├── companyInfo.js          # a "ficha" da cafeteria e as regras dos comandos de cor
│   ├── components/
│   │   ├── ChatForm.jsx        # o campo de mensagem
│   │   ├── ChatMessage.jsx     # cada balão da conversa
│   │   └── ChatbotIcon.jsx     # o ícone do robô
│   ├── img/img.png             # o logo da cafeteria
│   └── index.css
├── .env.example                # modelo do arquivo da chave
├── index.html
├── package.json
└── vite.config.js
```

## Créditos

Feito a partir do tutorial de chatbot com React e Gemini do
[CodingNepal](https://www.codingnepalweb.com/). Aqui ele ganhou a cafeteria em português e
os comandos de troca de cor.
