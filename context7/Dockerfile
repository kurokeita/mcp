FROM node:18-alpine

ENV NODE_ENV=production

WORKDIR /app

RUN npm install -g @upstash/context7-mcp

EXPOSE 3000

CMD ["sh", "-c", "context7-mcp --transport http"]