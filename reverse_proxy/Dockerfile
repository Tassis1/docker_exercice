FROM ubuntu:latest 

RUN apt-get update && apt-get install nginx -y

COPY nginx.conf /etc/nginx/nginx.conf:ro

EXPOSE 80

CMD [ "nginx", "-g", "daemon off;"]