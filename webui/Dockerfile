# Imagem leve para a Web UI de configuração do bridge
FROM python:3.12.16-alpine3.24

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .
COPY templates ./templates
COPY static ./static
COPY entrypoint.sh .
COPY healthcheck.sh .
RUN chmod 0755 entrypoint.sh healthcheck.sh

# The UI only writes the explicitly mounted configuration directories.
# The runtime user is still configurable by the image/runtime environment.
# Fixed IDs: the updater shares its state directory with 100:101.
RUN addgroup -S -g 101 webui && adduser -S -u 100 -G webui webui \
    && mkdir -p /data \
    && chown -R webui:webui /app /data

# Pull in Alpine security fixes. Runs after the user is created: the busybox
# upgrade adds a klogd account that would otherwise take 100:101.
RUN apk upgrade --no-cache
USER webui

EXPOSE 8080

CMD ["./entrypoint.sh"]
