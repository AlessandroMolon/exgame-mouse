# backend Dockerfile
FROM node:20-alpine

WORKDIR /usr/src/app

COPY package*.json ./

# Installa tutte le dipendenze (normali + dev)
RUN npm install

# Se mancano tipi TS per mongoose
RUN npm install --save-dev @types/mongoose

COPY . .

RUN npx tsc

EXPOSE 3000
ENV NODE_ENV=production

CMD ["node", "dist/index.js"]
