# Atividade Prática 1 - App Web com Express

Este projeto é um exemplo simples de aplicação web utilizando **Node.js + Express** para servir páginas HTML estáticas. 

O objetivo foi aprender e praticar noções básicas de:
- Como organizar um projeto web em pastas;
- Como criar rotas no backend;
- Como conectar HTML e CSS;
- Como exibir uma página `404` quando a rota não existe.

## Tecnologias utilizadas
- Node.js
- Express
- Dotenv
- HTML5
- CSS3 

## Estrutura do projeto
<pre> ```
app/ 
|- server.js 
|- package.json 
|- .env 
|- public/ 
|  |- assets/ 
|  |  |- css/ 
|  |  |- img/ 
|  |- pages/ 
|     |- index.html 
|     |- login.html 
|     |- cadastro.html 
|     |- 404.html
```
</pre>

## O que cada parte faz?
- `server.js`: inicializa o servidor Express, define as rotas e configura a pasta de arquivos estáticos,
- `public/assets`: arquivos de apoio da interface (CSS e imagens)
- `public/pages`: páginas HTML exibidas nas rotas
- `.env`:permite definir a porta do servidor (PORT)
- `main.css`: definição de estilo e formatação visual das páginas.

## Rotas da aplicação
- `/` -> página inicial (`index.html`)
- `/login` -> página de login  (`login.html`)
- `/cadastro` -> página de cadastro  (`cadastro.html`)
- qualquer outra rota -> página `404.html`

##Como executar o projeto
1. Instale as dependências:
`npm install`

2. Inicie o servidor:
`npm start` 

3. Abra o navegador:
`http://localhost:3001`

Caso queira utilizar outra porta, altere `PORT` no arquivo `.env`.

## Modo desenvolvimento
Caso queira rodar o programa com reinício automático ao salvar os arquivos:
`npm dev`

## Observações importante (para estudo)
- As páginas de login e cadastro são **exemplos de interface** . Ainda não há validação real de usuário no backend. 
- Os formulários estão prontos visualmente, mas não salvam dados em banco.
- O foco deste exemplo é aprender a estrutura, rotas e organização inicial. 