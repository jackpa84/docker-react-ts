# docker-react-ts

Projeto base para desenvolvimento com React, TypeScript, Vite e Docker.

## Requisitos
- Node.js
- Docker
- Git

## Passos após o clone

```sh
# Instale as dependências
npm install

# Gere a imagem Docker
docker build -t react-ts .

# Execute o container em modo desenvolvimento
# (hot reload, porta 3000, arquivos locais montados)
docker run -it --rm -p 3000:3000 -v $(pwd):/app -v /app/node_modules react-ts npm run dev
```

## Estrutura
- `src/`: código fonte React/TypeScript
- `index.html`: página principal
- `Dockerfile`: configuração do container
- `vite.config.ts`: configuração do Vite

## Acessando a aplicação
Abra o navegador em [http://localhost:3000](http://localhost:3000)

## Observações
- O hot reload funciona automaticamente ao editar arquivos em `src/`.
- O build de produção pode ser feito com `npm run build`.
