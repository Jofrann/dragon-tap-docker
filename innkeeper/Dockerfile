FROM node:20-alpine

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=4181

COPY package*.json ./

RUN npm ci --omit=dev

COPY src/ ./src/

RUN addgroup -S innkeeper && adduser -S innkeeper -G innkeeper

USER innkeeper

EXPOSE 4181

ENTRYPOINT ["node"]
CMD ["src/index.js"]
