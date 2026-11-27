# PI - Docker Compose e GitHub Actions

Projeto simples seguindo a opção PostgreSQL do roteiro. O Docker Compose sobe um contêiner de exemplo e o banco. A inicialização do PostgreSQL cria a tabela `usuarios` e insere um usuário inicial.

## Preparar

1. Se ainda não existir, copie `.env.example` para `.env`.
2. Confira `POSTGRES_PASSWORD` e use uma senha local.
3. Tenha Docker Desktop com Docker Compose instalado e aberto.

O arquivo `.env` é ignorado pelo Git. Não publique senhas reais no repositório.

## Subir localmente

```sh
docker compose up --build
```

O serviço `web` apenas imprime uma mensagem e encerra com sucesso, como no exercício do roteiro. O PostgreSQL continua ativo. Veja os contêineres, inclusive o que encerrou, com:

```sh
docker compose ps -a
```

Parar os serviços sem apagar o volume de dados:

```sh
docker compose down
```

O arquivo `init.sql` roda automaticamente na primeira inicialização do volume do PostgreSQL. O `init.js` é uma alternativa manual em Node.js para garantir que a tabela exista; use `npm install` e depois `npm start` enquanto o banco estiver acessível pela porta 5432.

## CI no GitHub

O workflow `.github/workflows/ci.yml` roda em `push` para `main` ou `master` e somente constrói a imagem Docker. Ele não publica imagem e não envia código para nenhum lugar. Para ativá-lo, adicione esta pasta a um repositório GitHub por conta própria.
