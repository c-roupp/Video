FROM ubuntu:24.04

###########
### Code ENV

## Node Crap
# update and install in one layer: a cached update layer goes stale and installs 404
RUN apt-get update -y && apt-get install -y ca-certificates curl nodejs npm

## Dot Net Crap
# install add-apt-repository and things
#RUN apt-get install -y software-properties-common

# add MSFT backports 
#RUN  add-apt-repository -y ppa:dotnet/backports

# install SDK
#RUN apt-get install -y dotnet-sdk-9.0


###########
### USER ENV

### Set up non root user

ARG USERNAME=vscode
ARG USER_UID=1001
ARG USER_GID=$USER_UID

# Create the user
RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME \
    #
    # [Optional] Add sudo support. Omit if you don't need to install software after connecting.
    && apt-get update \
    && apt-get install -y sudo \
    && echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

# ********************************************************
# * Anything else you want to do like clean up goes here *
# ********************************************************

# Set the default user. Omit if you want to keep the default as root.
USER $USERNAME

# Install Claude Code using official installer (installs to ~/.local/bin, on PATH via ~/.zshenv)
RUN curl -fsSL https://claude.ai/install.sh | bash

### Set up shell stuff

RUN sudo apt-get update -y && sudo apt-get install -y zsh git fonts-font-awesome wget

# Uses "Spaceship" theme with some customization. Uses some bundled plugins and installs some more from github
RUN sh -c "$(wget -O- https://github.com/deluan/zsh-in-docker/releases/download/v1.2.1/zsh-in-docker.sh)" -- \
    -t https://github.com/denysdovhan/spaceship-prompt \
    -a 'SPACESHIP_PROMPT_ADD_NEWLINE="false"' \
    -a 'SPACESHIP_PROMPT_SEPARATE_LINE="false"' \
    -p git \
    -p ssh-agent \
    -p https://github.com/zsh-users/zsh-autosuggestions \
    -p https://github.com/zsh-users/zsh-completions

# Same shell over SSH as in VS Code. VS Code opens zsh through its terminal profile; SSH
# uses the login shell, which useradd leaves at /bin/sh. sshd starts with a clean
# environment, so Dockerfile ENV and the rust feature's paths don't reach SSH, and neither
# does VS Code's COLORTERM=truecolor (without it Claude Code's colours wash out).
# ~/.zshenv is read by every zsh, interactive or not.
RUN sudo chsh -s /usr/bin/zsh $USERNAME
RUN printf '%s\n' \
      'typeset -U path' \
      'export CARGO_HOME=/usr/local/cargo' \
      'export RUSTUP_HOME=/usr/local/rustup' \
      'export PATH="$HOME/.local/bin:/usr/local/cargo/bin:$PATH"' \
      'export COLORTERM="${COLORTERM:-truecolor}"' \
      > ~/.zshenv