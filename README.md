<p align="center">
  <img src=".github/logo.svg" width="480" alt="Agenda de Manutenções">
</p>

# Agenda de Manutenções

Agenda de ordens de serviço de manutenção da imobiliária D.Lange, com calendário e tabela. Faz parte de um conjunto de sistemas internos que dividem o mesmo banco: controle jurídico, checklists de contrato e rescisão e agenda de desocupações.

## Stack

- HTML, CSS e JavaScript
- Funções serverless na Vercel
- PostgreSQL no Neon

## Arquitetura

- `index.html`: calendário, tabela e formulários
- `api/manutencoes`: listar, criar, editar e excluir (o navegador nunca acessa o banco direto)
- `api/_db.js`: conexão com o banco
- `db/schema.sql`: criação da tabela
- Configuração do banco em [`docs/configuracao.md`](docs/configuracao.md)

## Comandos

| Comando | Para que serve |
| :-- | :-- |
| `npm install` | instala as dependências |
| `vercel dev` | roda o site e a API localmente |
