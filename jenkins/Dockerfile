FROM jenkins/jenkins:lts-jdk21

USER root
RUN apt-get update && apt-get install -y \
    ansible \
    git \
    openssh-client \
    python3-pip \
    sshpass \
    curl \
    && rm -rf /var/lib/apt/lists/*

RUN ansible-galaxy collection install community.docker

USER jenkins
RUN jenkins-plugin-cli --plugins \
    ansible \
    git \
    workflow-aggregator \
    credentials-binding \
    ssh-agent
