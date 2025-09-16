FROM ubuntu:22.04

RUN apt-get update && apt-get upgrade -y && \
  apt-get install -y nginx python3 && \
  apt-get clean && \
  rm -rf /var/lib/apt/lists/*

COPY ./site /etc/nginx/sites-available/lb-lab
COPY ./nginx.conf /etc/nginx/nginx.conf

RUN ln -s /etc/nginx/sites-available/lb-lab /etc/nginx/sites-enabled/ 

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
