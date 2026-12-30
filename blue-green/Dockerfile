FROM nginx
RUN rm -rf /usr/share/nginx/html/*
RUN echo "<h1>Hi, FROM application version : 1.1.0</h1>" > /usr/share/nginx/html/index.html
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*