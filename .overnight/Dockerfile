FROM alpine:3.20
RUN apk add --no-cache bash >/dev/null
COPY .overnight/context.txt /context.txt
RUN echo "second-layer" >> /context.txt
