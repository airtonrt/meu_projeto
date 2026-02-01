FROM debian:bookworm

RUN apt update && apt install -y nginx \
    && rm -rf /var/lib/apt/lists/*

# Nginx vai escutar na porta 3000
RUN sed -i 's/listen 80 default_server;/listen 3000 default_server;/' /etc/nginx/sites-available/default

EXPOSE 3000

CMD ["nginx", "-g", "daemon off;"]

