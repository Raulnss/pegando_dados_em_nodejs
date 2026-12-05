# 🚀 Integração entre Front-end e Back-end com Node.js

## 📌 Sobre o Projeto

Este projeto demonstra uma comunicação entre **Front-end e Back-end**, utilizando JavaScript para enviar dados de um formulário para um servidor desenvolvido com Node.js e Express.

A aplicação permite que o usuário preencha um formulário com nome, e-mail e senha. Após o envio, os dados são encaminhados ao servidor por meio de uma requisição HTTP POST.

No Back-end, o servidor recebe os dados, processa a informação e retorna uma resposta em formato JSON contendo o e-mail recebido. Essa resposta é posteriormente exibida na interface do usuário.

O objetivo principal é demonstrar, na prática, como funciona a comunicação entre cliente e servidor utilizando a Fetch API e o Express.

## 🛠️ Tecnologias Utilizadas

- **HTML5:** Estruturação da interface e do formulário.
- **JavaScript:** Manipulação dos elementos da página e envio de requisições HTTP.
- **Node.js:** Ambiente de execução JavaScript no Back-end.
- **Express.js:** Framework utilizado para criação e gerenciamento do servidor.
- **Fetch API:** Comunicação assíncrona entre Front-end e Back-end.
- **JSON:** Formato utilizado para transportar os dados entre cliente e servidor.
- **Nodemon:** Ferramenta para reinicialização automática do servidor durante o desenvolvimento.

## ⚙️ Funcionalidades

- Formulário para inserção de nome, e-mail e senha.
- Captura dos dados utilizando JavaScript.
- Envio das informações ao servidor por meio de uma requisição POST.
- Recebimento e processamento dos dados utilizando Express.
- Retorno de uma resposta no formato JSON.
- Exibição dinâmica da resposta do servidor na interface.
- Tratamento básico de erros durante a comunicação.

## 🔄 Como Funciona?

O funcionamento da aplicação segue um fluxo simples de comunicação entre cliente e servidor:

1. O usuário acessa a página inicial da aplicação.
2. Preenche os campos de nome, e-mail e senha.
3. Ao clicar no botão **Enviar Dados**, uma função JavaScript é executada.
4. Os valores dos campos são organizados em um objeto JavaScript.
5. A Fetch API envia os dados para a rota `/contact` por meio de uma requisição HTTP POST.
6. O servidor Node.js, utilizando Express, recebe os dados através de `req.body`.
7. O Back-end recupera o e-mail enviado e retorna uma resposta JSON.
8. O JavaScript recebe a resposta e atualiza a interface, exibindo a mensagem retornada pelo servidor.

## 📊 Fluxo de Comunicação

```text
┌──────────────────────────┐
│        FRONT-END         │
│                          │
│  Nome                    │
│  E-mail                  │
│  Senha                   │
│                          │
│  [ Enviar Dados ]        │
└────────────┬─────────────┘
             │
             │ Fetch API
             │ HTTP POST
             ▼
┌──────────────────────────┐
│        BACK-END          │
│                          │
│       Node.js            │
│       Express            │
│                          │
│    Rota /contact         │
│                          │
│    Recebe os dados       │
│    Processa o e-mail     │
└────────────┬─────────────┘
             │
             │ Resposta JSON
             ▼
┌──────────────────────────┐
│        FRONT-END         │
│                          │
│   Recebe a resposta      │
│   Atualiza a interface   │
│                          │
│   Exibe a mensagem       │
└──────────────────────────┘
```

## 📂 Estrutura do Projeto

```text
📁 projeto/
│
├── 📄 index.html
├── 📄 index.js
├── 📄 package.json
└── 📄 package-lock.json
```

| Arquivo | Descrição |
|---|---|
| `index.html` | Contém a interface e o formulário utilizado para enviar os dados. |
| `index.js` | Implementa o servidor Node.js e a rota responsável por receber as informações. |
| `package.json` | Gerencia as dependências e os scripts do projeto. |
| `package-lock.json` | Registra as versões exatas das dependências instaladas. |

## 💻 Como Executar o Projeto

### Pré-requisitos

Antes de começar, você precisa ter instalado:

- [Node.js](https://nodejs.org/)
- npm (geralmente instalado junto com o Node.js).
- Um editor de código, como o [Visual Studio Code](https://code.visualstudio.com/).

### 1. Clone o repositório

```bash
git clone https://github.com/Raulnss/pegando_dados_em_nodejs.git
```

### 2. Entre na pasta do projeto

```bash
cd pegando_dados_em_nodejs
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Inicie o servidor

```bash
npm run app
```

O servidor será iniciado na porta `3000`.

### 5. Acesse a aplicação

Abra o navegador e acesse:

```text
http://localhost:3000
```

## 📡 Endpoint da API

A aplicação possui uma rota responsável por receber os dados enviados pelo formulário.

| Propriedade | Valor |
|---|---|
| **Rota** | `/contact` |
| **Método HTTP** | `POST` |
| **Formato** | `application/json` |

### Exemplo de requisição

```json
{
  "name": "João",
  "email": "joao@email.com",
  "senha": "12345678"
}
```

### Exemplo de resposta

```json
{
  "message": "Email joao@email.com recebido com sucesso!"
}
```

## 🎯 Objetivo de Aprendizado

Este projeto foi desenvolvido com o propósito de praticar conceitos fundamentais do desenvolvimento Web, especialmente:

- Integração entre Front-end e Back-end.
- Criação de servidores utilizando Node.js.
- Utilização do framework Express.
- Manipulação de requisições HTTP.
- Envio e recebimento de dados utilizando JSON.
- Comunicação assíncrona com a Fetch API.
- Manipulação dinâmica do DOM.

## 🔒 Observação sobre Segurança

Este projeto possui finalidade educacional e demonstra conceitos básicos de comunicação entre cliente e servidor.

Atualmente, os dados são recebidos pelo servidor sem autenticação, validação completa ou armazenamento em banco de dados. Além disso, a senha é transmitida sem criptografia própria da aplicação.

Em aplicações reais, é fundamental implementar validação dos dados, comunicação HTTPS e armazenamento seguro de senhas utilizando algoritmos apropriados de hash.

## 👨‍💻 Autor

Desenvolvido como projeto de estudo para praticar integração entre JavaScript, Node.js e Express.

---

⭐ Se este projeto foi útil para seus estudos, considere deixar uma estrela no repositório!
