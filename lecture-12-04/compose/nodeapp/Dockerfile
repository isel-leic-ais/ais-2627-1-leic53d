# Dockerfile with a better use of layer cache

FROM node:alpine

# some metadata
#LABEL mantainer="Jorge Martins"

#define work directory eventually creating it
WORKDIR /nodeapp

COPY [ "package.json", "./" ]

RUN npm install

COPY [ "nodeapp.js", "./" ]
ENV NODE_PORT=4000
CMD ["node", "nodeapp.js"]
