FROM ros:humble

ARG USERNAME=doogros
ARG USER_UID=1000
ARG USER_GID=1000

RUN groupadd --gid ${USER_GID} ${USERNAME} && \
    useradd --uid ${USER_UID} \
            --gid ${USER_GID} \
            --create-home \
            --shell /bin/bash \
            ${USERNAME}

RUN apt-get update && \
    apt-get install -y \
    git \
    vim \
    build-essential \
    python3-pip \
    python3-colcon-common-extensions \
    && rm -rf /var/lib/apt/lists/*

USER ${USERNAME}

RUN echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc

WORKDIR /home/${USERNAME}
