FROM python:3.12-slim

# Evita prompts
ENV DEBIAN_FRONTEND=noninteractive

# Instala dependências básicas
RUN apt-get update && apt-get install -y \
    build-essential \
    libglib2.0-0 \
    libgl1\
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Cria workspace
WORKDIR /workspace

# Copia requirements
COPY ../requirements.txt /workspace/

# Instala libs de ML
RUN pip install --no-cache-dir -r requirements.txt

# Mantém container vivo
CMD ["sleep", "infinity"]