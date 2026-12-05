# Integração entre Front-end e Back-end com Node.js

Demonstração de comunicação entre Front-end e Back-end utilizando JavaScript, Node.js e Express, permitindo o envio de dados de um formulário e o recebimento de respostas do servidor em tempo real.

---

## Sobre o projeto

Este projeto demonstra a integração entre uma interface Front-end e um servidor Back-end desenvolvido com Node.js e Express.

A aplicação possui um formulário com três campos: nome, e-mail e senha. Por meio do JavaScript, os dados preenchidos pelo usuário são enviados ao servidor utilizando a Fetch API e uma requisição HTTP POST.

No Back-end, o servidor recebe os dados, processa o e-mail informado e retorna uma resposta no formato JSON. Essa resposta é recebida pelo JavaScript e exibida dinamicamente na interface.

O projeto tem como objetivo explorar os fundamentos da comunicação entre cliente e servidor, utilizando tecnologias JavaScript tanto no Front-end quanto no Back-end.

## Funcionalidades

- Formulário para inserção de nome, e-mail e senha.
- Captura dos dados utilizando JavaScript.
- Envio das informações ao servidor por meio de requisições HTTP POST.
- Recebimento e processamento dos dados utilizando Express.
- Retorno de respostas no formato JSON.
- Exibição dinâmica da resposta do servidor na interface.
- Tratamento básico de erros durante a comunicação.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estruturação da interface e do formulário. |
| JavaScript | Manipulação do DOM e envio de requisições HTTP. |
| Node.js | Ambiente de execução JavaScript no Back-end. |
| Express.js | Criação e gerenciamento do servidor. |
| Fetch API | Comunicação assíncrona entre Front-end e Back-end. |
| JSON | Formato utilizado para transportar os dados. |
| Nodemon | Reinicialização automática do servidor durante o desenvolvimento. |

## Arquitetura do projeto

A aplicação utiliza uma arquitetura simples de comunicação entre cliente e servidor.

```text
+-------------------------------+
|           FRONT-END           |
|                               |
|             HTML              |
|          JavaScript           |
|                               |
| - Campo de nome               |
| - Campo de e-mail             |
| - Campo de senha              |
| - Envio dos dados             |
+---------------+---------------+
                |
                | Fetch API
                | HTTP POST
                |
                v
+-------------------------------+
|           BACK-END            |
|                               |
|            Node.js            |
|            Express            |
|                               |
| - Recebimento dos dados       |
| - Processamento do e-mail     |
| - Geração da resposta JSON    |
+---------------+---------------+
                |
                | Resposta JSON
                |
                v
+-------------------------------+
|           FRONT-END           |
|                               |
| - Recebimento da resposta     |
| - Atualização da interface    |
| - Exibição da mensagem        |
+-------------------------------+
