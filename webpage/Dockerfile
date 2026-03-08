FROM nginx:latest
# removed default web page of nginx webserver
RUN rm -rf /usr/shar/nginx/html/*
# using my index.html as web page server
COPY index.html /usr/share/nginx/html/
#exposing port 80 so nginx can serve the webpage at that port
EXPOSE 80