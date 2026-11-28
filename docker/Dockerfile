FROM --platform=$TARGETPLATFORM node:16-alpine3.15
EXPOSE 8088
WORKDIR /data/api
COPY package.json /data/api/package.json
RUN npm install
COPY . /data/api
CMD ["node", "/data/api/app.js"]
