FROM node:12
WORKDIR /app
COPY . .
RUN npm install && npm run build
RUN npm install -g http-server
EXPOSE 4200
CMD ["http-server", "dist/angular", "-p", "4200"]
