# Use a imagem oficial leve do Node.js
FROM node:20-alpine

WORKDIR /app

# Copia arquivos de dependência
COPY package*.json ./

# Instala todas as dependências
RUN npm install

# Copia o restante do código-fonte (incluindo a pasta /prisma)
COPY . .

# Gera os tipos do Prisma Client
RUN npx prisma generate

# Compila o projeto NestJS para produção (gera a pasta /dist)
RUN npm run build

# Expõe a porta padrão do NestJS
EXPOSE 3000

# Executa as migrações no banco e inicia o servidor
CMD ["sh", "-c", "npx prisma db push && if [ -f dist/main.js ]; then node dist/main.js; else node dist/src/main.js; fi"]