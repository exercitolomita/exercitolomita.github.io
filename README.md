# QG Digital — Exército de Lomita

Portal e painel administrativo do Exército de Lomita (OneState RP).

**Endereço do site:** https://exercitolomita.github.io/
O endereço antigo (jaironovais15.github.io/qg-exercito-lomita) leva automaticamente para este.

## Como o site funciona
- O site é um único arquivo, `index.html`, publicado pelo GitHub Pages a partir da branch `main`.
  Cada alteração salva aparece no ar em cerca de 1 a 2 minutos.
- Contas e dados ficam no Firebase (projeto `qg-exercito-lomita`): login com nome no jogo, e-mail e senha,
  com confirmação do e-mail por link, e banco de dados Firestore.
- As regras de acesso ao banco ficam em `firestore.rules`. Depois de alterar esse arquivo, é preciso
  publicar as regras no console do Firebase (Firestore › Regras › Publicar).

## Administração
- `exercitobrasileirolomita@gmail.com` é a administradora principal. Só ela concede ou retira
  a marca "Admin geral" de outras contas, na aba Acessos do painel do comando.
- Os níveis de acesso (pendente, militar, comando, Alto Comando), o CED e a agenda geral
  são definidos na mesma aba.
