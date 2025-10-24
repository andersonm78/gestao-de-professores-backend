Passos para Rodar Microserviço Gestão de Professor:

. Abrir o Xampp > Start MySQL;

-----------------------------------------------------------------------

Passo a passo para rodar "escola_login-main":

1-Acessar "Downloads\escola_login-main\escola_login-main" no cmd;

2-Conferir o código de "conexao.js" abaixo:

import mysql from "mysql2/promise";

const conexao = await mysql.createConnection({
  host: "127.0.0.1",
  port: 3306,
  user: "root",
  password: "",
  database: "gestao_escolar",
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0,
});

console.log("Conectado ao banco de dados MySQL!");

export default conexao;

3-Rodar "npm run dev" no terminal do VS Code;

-----------------------------------------------------------------------

Passo a passo para rodar "escola-gestao":

1-Acessar "Downloads\tentativa2\escola-gestao" no cmd;

2-Rodar "npm start" no terminal do VS Code;

3-Abrir "http://localhost:3000" para executar o projeto;

4-Para acessar, preencha com Email: "admin@escola.com" e 
Senha: "1234";

-----------------------------------------------------------------------

Passo a passo para rodar "escola_appaluno-main":

1-Acessar "Downloads\escola_appaluno-main\escola_appaluno-main" no cmd;

2-Conferir o código de "conexao.js" abaixo:

import mysql from "mysql2/promise";

const conexao = await mysql.createConnection({
  host: "127.0.0.1",
  port: 3306,
  user: "root",
  password: "",
  database: "gestao_escolar",
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0,
});

console.log("Conectado ao banco de dados MySQL!");

export default conexao;

3-Rodar "npm run dev" no terminal do VS Code;

-----------------------------------------------------------------------

Passo a passo para rodar "escola_appprofessor-main":

1-Acessar "Downloads\escola_appprofessor-main" no cmd;

2-Conferir o código de "conexao.js" abaixo:

import mysql from "mysql2/promise";

const conexao = await mysql.createConnection({
  host: "edumysql.acesso.rj.senac.br",
  port: 3306,
  user: "20252_prjint5",
  password: "Senac@2025",
  database: "20252_prjint5_andersonsilva",
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0,
});

console.log("Conectado ao banco de dados MySQL!");

export default conexao;

3-Rodar "npm run dev" no terminal do VS Code;
