# DevBook API

API REST de uma rede social, escrita em **Go** com PostgreSQL. Permite cadastrar usuários, seguir outros usuários, publicar e curtir.

A interface web está em [dev-book-application-web](https://github.com/LucasBarbosaRocha/dev-book-application-web), que também tem um [vídeo de demonstração](https://youtu.be/BF60wRh9cDc).

Projeto de estudo, baseado neste [curso da Udemy](https://www.udemy.com/course/aprenda-golang-do-zero-desenvolva-uma-aplicacao-completa/).

## O que o projeto mostra

- Rotas com `gorilla/mux` e middlewares de log e autenticação.
- Login com JWT, válido por 6 horas.
- Senhas gravadas com hash bcrypt.
- Acesso ao banco com `database/sql`, sem ORM, em repositórios.
- Regras de autorização: cada usuário só altera a própria conta e as próprias publicações.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `src/router` | Rotas e quais exigem autenticação |
| `src/middlewares` | Log e verificação do token |
| `src/controllers` | Tratamento das requisições |
| `src/modelos` | Usuário, publicação e validações |
| `src/repositorios` | Consultas SQL |
| `src/autenticacao` e `src/seguranca` | JWT e bcrypt |
| `sql` | Criação das tabelas e dados de exemplo |

## Como executar

Pré-requisitos: Go e Docker.

```shell
docker compose up -d
cp example.env .env
go run main.go
```

O Docker sobe o PostgreSQL com as tabelas e três usuários de exemplo. A API fica em http://localhost:5000.

Para usar um PostgreSQL já instalado, execute `sql/sql.sql` e, se quiser os exemplos, `sql/dados.sql`. Depois ajuste o `.env`.

## Exemplo de uso

Faça login com um usuário de exemplo:

```shell
curl -X POST localhost:5000/login -d '{"email": "usuario1@gmail.com", "senha": "123456"}'
```

Use o token da resposta nas demais rotas:

```shell
curl localhost:5000/publicacoes -H 'Authorization: Bearer <token>'
```

## Rotas

Todas exigem token, exceto o login e o cadastro.

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/login` | Autentica e devolve o token |
| `POST` | `/usuarios` | Cadastra um usuário |
| `GET` | `/usuarios?usuario={texto}` | Busca por nome ou nick |
| `GET` | `/usuarios/{id}` | Busca um usuário |
| `PUT` | `/usuarios/{id}` | Atualiza a própria conta |
| `DELETE` | `/usuarios/{id}` | Exclui a própria conta |
| `POST` | `/usuarios/{id}/atualizar-senha` | Troca a própria senha |
| `POST` | `/usuarios/{id}/seguir` | Segue um usuário |
| `POST` | `/usuarios/{id}/parar-de-seguir` | Deixa de seguir |
| `GET` | `/usuarios/{id}/seguidores` | Lista os seguidores |
| `GET` | `/usuarios/{id}/seguindo` | Lista quem o usuário segue |
| `GET` | `/usuarios/{id}/publicacoes` | Lista as publicações do usuário |
| `POST` | `/publicacoes` | Cria uma publicação |
| `GET` | `/publicacoes` | Feed: publicações próprias e de quem o usuário segue |
| `GET` | `/todasPublicacoes` | Mural: publicações de todos |
| `GET` | `/publicacoes/{id}` | Busca uma publicação |
| `PUT` | `/publicacoes/{id}` | Atualiza uma publicação própria |
| `DELETE` | `/publicacoes/{id}` | Exclui uma publicação própria |
| `POST` | `/publicacoes/{id}/curtir` | Curte |
| `POST` | `/publicacoes/{id}/descurtir` | Remove uma curtida |

## Limitações conhecidas

- Não há testes automatizados.
- A curtida é só um contador: o mesmo usuário pode curtir mais de uma vez.
- Buscar um id que não existe devolve `200` com os campos vazios, em vez de `404`.
