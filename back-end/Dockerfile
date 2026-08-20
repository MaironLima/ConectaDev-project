# Use a imagem oficial leve do Node.js
FROM node:20-alpine

WORKDIR /app

# Copia arquivos de dependência
COPY package*.json ./

# Instala as dependências do projeto
RUN npm install

# Copia o restante do código-fonte
COPY . .

# Compila o projeto NestJS para produção (gera a pasta /dist)
RUN npm run build

# Expõe a porta padrão do NestJS
EXPOSE 3000

# Executa a versão compilada em produção
CMD ["node", "dist/main.js"]