FROM node:22-alpine
RUN npm install -g npm@latest
RUN apk update && apk upgrade

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .

RUN addgroup -S app && adduser -S app -G app
USER app

EXPOSE 3500

CMD ["node", "index.js"]