# a not good Dockerfilr not optimizing layers nor start cmd
FROM ubuntu:latest
LABEL mantainer="Jorge Martins"

RUN apt update
RUN apt install -y iproute2
RUN apt install -y bind9-dnsutils
RUN apt install -y iputils-ping

CMD  /bin/bash

