# Rejilla de diagnóstico — Dockerfile.original

| Línea | Instrucción | Falla identificada | Categoría |
|---|---|---|---|
| 14 | FROM python:3.12 | | |
| 16 | WORKDIR /app | | |
| 18 | COPY . . | | |
| 20 | RUN apt-get install build-essential curl vim git postgresql-client | | |
| 22 | RUN pip install --upgrade pip | | |
| 24 | RUN pip install -r app/requirements.txt | | |
| 26 | RUN pip install pytest black flake8 ipython httpx | | |
| 28 | ENV DB_PASSWORD=Sup3rS3cret2026 | | |
| 30 | RUN echo "$DB_PASSWORD" > /app/.dbpass | | |
| 32 | RUN rm /app/.dbpass | | |
| 34 | EXPOSE 8000 | | |
| 36 | CMD python -m uvicorn ... | | |
| — | (archivo ausente en el repositorio) | | |

Total identificadas: __ de 14








## Diagnóstico

| Linea | Falla identificada | Categoria |
|---|---|---|
| 26 | 95,5 MB de herramientas de desarrollo y pruebas que la API no ejecuta en runtime | tamano |
| 22 | 19,8 MB por reinstalar pip que ya estaba presente; version no fijada | tamano / reproducibilidad |
| 28 | credencial en claro en los metadatos de la imagen (Config.Env) | seguridad |
| 36 | CMD en forma shell, el PID 1 termina siendo el interprete y no reenvia SIGTERM al proceso | seguridad |
| -- | falta .dockerignore, el contexto entra sin filtrar y quedan .git, README, Makefile, docs y entrega dentro de la imagen | tamano |
