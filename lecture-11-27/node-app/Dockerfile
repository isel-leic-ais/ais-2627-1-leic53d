FROM node:alpine

# some metadata
#LABEL mantainer="Jorge Martins"

#define work directory eventually creating it
WORKDIR /nodeapp

COPY [ "nodeapp.js", "package.json", "./" ]


RUN npm install
ENV NODE_PORT=4000
CMD ["node", "nodeapp.js"]
