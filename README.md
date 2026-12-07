# PUC Foodie

Tela de login e cadastro de um app para o restaurante da PUC-Rio. Aqui está só o front-end, feito em React, com Tailwind no visual, ícones do Lucide e login pelo Firebase Authentication.

## Como rodar

Precisa do Node.js 14 ou mais novo.

```bash
npm install
npm start
```

Antes, crie um projeto no [Firebase](https://console.firebase.google.com), ative o login por email e coloque as credenciais em `src/firebase.js`.

## Arquivos principais

- `src/App.js`: formulário de login e cadastro
- `src/firebase.js`: configuração do Firebase
- `src/App.css`: estilos
