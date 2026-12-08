# PUC Foodie

A ideia é um app tipo um iFood da PUC-Rio: um lugar para ver os cardápios e os preços dos restaurantes do campus. Por enquanto está pronta a primeira parte, a entrada no app.

## O que já funciona

- login e cadastro com email e senha pelo Firebase Authentication
- dois tipos de cadastro: cliente (nome, email, telefone e data de nascimento) e restaurante (CNPJ, endereço, CEP, alvará e licença sanitária)
- máscaras e validação nos campos, como telefone e data

Feito em React, com Tailwind no visual e ícones do Lucide.

## Como rodar

Precisa do Node.js 14 ou mais novo.

```bash
npm install
npm start
```

Antes, crie um projeto no [Firebase](https://console.firebase.google.com), ative o login por email e coloque as credenciais em `src/firebase.js`.

## Arquivos principais

- `src/App.js`: telas de login e dos dois cadastros
- `src/firebase.js`: configuração do Firebase
- `src/App.css`: estilos
