# Entrega — Taller

**Estudiantes:** Carlos Castro

**Fecha:** 3 de agosto de 2026

**Rama:** taller-castro

\---

## 1\. Tabla comparativa




| Métrica | Original | Optimizada | Mejora | Comando usado |

|---|---|---|---|---|

| Tamaño | 481,4 MB | 55,7 MB | -88,4% | `./scripts/medir.sh` |

| Capas | 15 | 9 | -6 | `docker image inspect --format '{{len .RootFS.Layers}}'` |

| Build en frío | 4m33s | 1m15s | -72% | `time docker build --no-cache` |

| Rebuild tras cambio de código | 33,626 s | 0,948 s | 35x mas rapido | `time docker build` |

| Usuario efectivo | root | appuser | corregido | `docker image inspect --format '{{.Config.User}}'` |

| Prueba funcional | PASA | PASA | se mantiene | `./scripts/prueba-funcional.sh` |---

## 2\. Fallas identificadas

Encontramos 14 de 14.

| # | Falla | Linea | Correccion aplicada | Concepto |
|---|---|---|---|---|
| 1 | 95,5 MB de herramientas de desarrollo y pruebas que la API no ejecuta en runtime | 26 | ver Dockerfile | tamano |
| 2 | 19,8 MB por reinstalar pip que ya estaba presente; version no fijada | 22 | ver Dockerfile | tamano / reproducibilidad |
| 3 | credencial en claro en los metadatos de la imagen (Config.Env) | 28 | ver Dockerfile | seguridad |
| 4 | CMD en forma shell, el PID 1 termina siendo el interprete y no reenvia SIGTERM al proceso | 36 | ver Dockerfile | seguridad |
| 5 | falta .dockerignore, el contexto entra sin filtrar y quedan .git, README, Makefile, docs y entrega dentro de la imagen | -- | ver Dockerfile | tamano |
| 6 | Copiar todo el contexto antes de instalar dependencias invalida la cache de los cuatro RUN siguientes al cambiar una linea de codigo (33,6 s de rebuild) | 18 | ver Dockerfile | cache |
| 7 | curl y git ya vienen en la imagen base, el log dice already the newest version | 20 | ver Dockerfile | tamano |
| 8 | postgresql-client, vim y build-essential no los usa la aplicacion, no hay conexion a base de datos en main.py ni en requirements | 20 | ver Dockerfile | tamano |
| 9 | la capa pesa 86,4 MB pero apt declaro 56,9 MB, la diferencia son los indices de apt-get update que quedan en var lib apt lists | 20 | ver Dockerfile | tamano |
| 10 | escribe la contrasena a disco durante el build, la capa pesa 12,3 kB y queda en el blob de forma permanente | 30 | ver Dockerfile | seguridad |
| 11 | el rm no elimina nada, agrega 8,19 kB con el marcador whiteout, las capas son inmutables y aditivas | 32 | ver Dockerfile | seguridad |
| 12 | tag mutable python:3.12, Docker resolvio sha256:7ad6d21a pero ese digest cambia con cada actualizacion de la base y el build deja de ser reproducible | 14 | ver Dockerfile | reproducibilidad |
| 13 | imagen base completa de 1187,6 MB con la cadena buildpack-deps, herramientas de compilacion que la aplicacion no necesita en runtime | 14 | ver Dockerfile | tamano |
| 14 | instala sin fijar version, el build de hoy y el de dentro de seis meses traen versiones distintas de pytest, black, flake8, ipython y httpx | 26 | ver Dockerfile | reproducibilidad |
| 15 | apt-get install sin no-install-recommends arrastra libgpm2, libsodium23, vim-common, vim-runtime y xxd que nadie pidio | 20 | ver Dockerfile | tamano / reproducibilidad |


\---

## 3\. El secreto

**¿La imagen pesa menos después del `rm`?**

No, pesa mas. Las capas de una imagen son inmutables y aditivas: el `rm` no puede borrar contenido de una capa anterior, solo escribe un marcador whiteout (`app/.wh..dbpass`) que ocupa 8,19 kB. El archivo original de 12,3 kB sigue intacto en el blob de la capa que lo creo.

**¿La contraseña sigue siendo recuperable? Evidencia:**

```
=== blobs que contienen dbpass ===
BLOB: blobs/sha256/14bc8b28d67f0b23a0f88b0f36e6de1d4bc0c8f0069d4bb63b6bf35e0e12aa27
app/.dbpass
BLOB: blobs/sha256/5f6ab90f0e1b8a86e37bc31dd7ae3e88b5d0a9c1d0c4e4c1cf4a53a2b8a5a5a3
app/.wh..dbpass

=== contenido extraido ===
Sup3rS3cret2026
```

**¿Cuál es la forma correcta de manejar ese secreto?**

Depende del tipo. Para un secreto necesario durante la construccion se usa
RUN --mount=type=secret, que monta el valor en un tmpfs solo mientras corre esa
instruccion y no persiste en ninguna capa ni en el historial. Pero una credencial de
base de datos es un secreto de runtime: no pertenece al build. Se inyecta al arrancar
el contenedor con docker run -e o mediante un gestor de secretos. El principio es que
la imagen es un artefacto inmutable y potencialmente publico; todo lo que dependa del
entorno entra en tiempo de ejecucion. En el Dockerfile optimizado se eliminaron las
tres instrucciones (ENV, echo y rm).

\---

## 4\. Comparativa de imágenes base

| Base | Tamaño final | Tiempo de build | Observaciones |

|---|---|---|---|

| `python:3.12` | 405,6 MB | 27,97 s | Incluye la cadena buildpack-deps: 1187,6 MB de base con herramientas de compilacion innecesarias en runtime |

| `python:3.12-slim` | 55,7 MB | 21,46 s | Menor tamano y menor tiempo de build. Mantiene glibc, compatible con las ruedas manylinux de PyPI |

| `python:3.12-alpine` | 57,6 MB | 59,55 s | Descartada: mayor tamano, mayor tiempo de build e incompatibilidad de herramientas (adduser en lugar de useradd) |**Cuál elegiríamos para producción y por qué:**

python:3.12-slim. La base completa arrastra 1187,6 MB de buildpack-deps que no se usan en runtime, y alpine no compensa: pesa mas (57,6 MB frente a 55,7 MB), tarda casi el triple (59,55 s frente a 21,46 s) y obliga a cambiar herramientas del sistema (adduser en lugar de useradd).

\---

## 5\. Un cambio que intentamos y no funcionó

**Qué intentamos:**

Construir la imagen sobre python:3.12-alpine con el mismo Dockerfile parametrizado
con ARG BASE, para comparar las tres bases en condiciones identicas.

**Qué pasó:**

El build murio en 1,2 segundos, en la tercera instruccion:
/bin/sh: useradd: not found
ERROR: process "/bin/sh -c useradd --create-home --uid 10001 appuser" exit code: 127

**Por qué no funcionó:**

useradd proviene del paquete shadow, que Debian incluye y Alpine no. Alpine usa
BusyBox, que aporta adduser con sintaxis distinta. Un Dockerfile no es portable
entre distribuciones solo por cambiar la linea FROM. La correccion fue usar
adduser -D -u 10001 appuser, con lo que el build completo. El resultado confirmo
que Alpine tampoco convenia: 57,6 MB frente a 55,7 MB y 59,55 s frente a 21,46 s.

\---

## 6\. Nuestro Dockerfile final

```dockerfile
FROM python:3.12-slim@sha256:57cd7c3a7a273101a6485ba99423ee568157882804b1124b4dd04266317710de
RUN useradd --create-home --uid 10001 appuser
WORKDIR /app
COPY app/requirements.txt ./app/requirements.txt
RUN pip install --no-cache-dir -r app/requirements.txt
COPY --chown=appuser:appuser app/ ./app/
USER appuser
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD ["python", "-c", "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8000/health').status==200 else 1)"]
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

