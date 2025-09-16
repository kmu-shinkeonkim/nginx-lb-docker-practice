FROM ubuntu:22.04

RUN apt-get update && apt-get upgrade -y && \
  apt-get install -y nginx python3 && \
  apt-get clean && \
  rm -rf /var/lib/apt/lists/*


RUN mkdir /app
WORKDIR /app

COPY index.html /app/index.html

CMD ["python3", "-m", "http.server", "5001", "--directory", "/app"]

EXPOSE 5001
