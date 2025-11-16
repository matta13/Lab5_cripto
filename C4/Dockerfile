FROM ubuntu:22.10

# Evitar preguntas interactivas durante la instalación
ENV DEBIAN_FRONTEND=noninteractive

# Cambiar a repositorios old-releases
RUN sed -i 's/archive.ubuntu.com/old-releases.ubuntu.com/g' /etc/apt/sources.list && \
    sed -i 's/security.ubuntu.com/old-releases.ubuntu.com/g' /etc/apt/sources.list

# Actualizar e instalar paquetes (tanto cliente como servidor SSH)
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    openssh-client \
    openssh-server \
    tcpdump \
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

# Crear usuario prueba para conexiones SSH
RUN useradd -m -s /bin/bash prueba && \
    echo 'prueba:prueba' | chpasswd

# Configurar SSH Server
RUN mkdir -p /var/run/sshd && \
    # Permitir conexiones con password
    sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
    sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin no/' /etc/ssh/sshd_config && \
    # Permitir que el usuario prueba se conecte
    echo "AllowUsers developer prueba" >> /etc/ssh/sshd_config

# Exponer puerto SSH
EXPOSE 22

# Script de inicio integrado en el CMD
CMD service ssh start && \
    echo "Servidor SSH iniciado. Contenedor listo para conexiones." && \
    echo "Usuarios disponibles:" && \
    echo "  developer:password" && \
    echo "  prueba:prueba" && \
    echo "Puerto SSH: 22" && \
    /bin/bash