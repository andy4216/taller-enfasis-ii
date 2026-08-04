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









## Diagnóstico

| Linea | Falla identificada | Categoria |
|---|---|---|
| 26 | 95,5 MB de herramientas de desarrollo y pruebas que la API no ejecuta en runtime | tamano |
| 22 | 19,8 MB por reinstalar pip que ya estaba presente; version no fijada | tamano / reproducibilidad |
| 28 | credencial en claro en los metadatos de la imagen (Config.Env) | seguridad |
| 36 | CMD en forma shell, el PID 1 termina siendo el interprete y no reenvia SIGTERM al proceso | seguridad |
| -- | falta .dockerignore, el contexto entra sin filtrar y quedan .git, README, Makefile, docs y entrega dentro de la imagen | tamano |
| 18 | Copiar todo el contexto antes de instalar dependencias invalida la cache de los cuatro RUN siguientes al cambiar una linea de codigo (33,6 s de rebuild) | cache |
| 20 | curl y git ya vienen en la imagen base, el log dice already the newest version | tamano |
| 20 | postgresql-client, vim y build-essential no los usa la aplicacion, no hay conexion a base de datos en main.py ni en requirements | tamano |
| 20 | la capa pesa 86,4 MB pero apt declaro 56,9 MB, la diferencia son los indices de apt-get update que quedan en var lib apt lists | tamano |
| 30 | escribe la contrasena a disco durante el build, la capa pesa 12,3 kB y queda en el blob de forma permanente | seguridad |
| 32 | el rm no elimina nada, agrega 8,19 kB con el marcador whiteout, las capas son inmutables y aditivas | seguridad |
| 14 | tag mutable python:3.12, Docker resolvio sha256:7ad6d21a pero ese digest cambia con cada actualizacion de la base y el build deja de ser reproducible | reproducibilidad |
| 14 | imagen base completa de 1187,6 MB con la cadena buildpack-deps, herramientas de compilacion que la aplicacion no necesita en runtime | tamano |
| 26 | instala sin fijar version, el build de hoy y el de dentro de seis meses traen versiones distintas de pytest, black, flake8, ipython y httpx | reproducibilidad |

| 20 | apt-get install sin no-install-recommends arrastra libgpm2, libsodium23, vim-common, vim-runtime y xxd que nadie pidio | tamano / reproducibilidad |

Total identificadas: 14 de 14
