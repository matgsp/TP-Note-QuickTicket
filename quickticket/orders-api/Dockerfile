FROM node:20-alpine

WORKDIR /app

# Dependances d'abord : ce layer ne change pas tant que package*.json ne bouge pas.
COPY package*.json ./
RUN npm install --omit=dev

# Code applicatif ensuite (src/).
COPY . .

EXPOSE 4000

CMD ["npm", "start"]
