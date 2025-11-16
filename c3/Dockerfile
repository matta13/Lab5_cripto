FROM ubuntu:20.10

# Evitar preguntas interactivas durante la instalación
ENV DEBIAN_FRONTEND=noninteractive

# Cambiar a repositorios old-releases
RUN sed -i 's/archive.ubuntu.com/old-releases.ubuntu.com/g' /etc/apt/sources.list && \
    sed -i 's/security.ubuntu.com/old-releases.ubuntu.com/g' /etc/apt/sources.list

# Actualizar e instalar paquetes
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    openssh-client \
    curl \
    wget \
    vim \
    nano \
    git \
    htop \
    sudo \
    iputils-ping \
    net-tools \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Comando por defecto
CMD ["/bin/bash"]