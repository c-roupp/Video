FROM ubuntu

RUN apt-get update -y && apt-get clean -y
    
###########
### Code ENV

## Node Crap

RUN apt-get install -y nodejs
RUN apt-get install -y npm

## Dot Net Crap
# install add-apt-repository and things
#RUN apt-get install -y software-properties-common

# add MSFT backports 
#RUN  add-apt-repository -y ppa:dotnet/backports

# install SDK
#RUN apt-get install -y dotnet-sdk-9.0

# install Claude
RUN npm install -g @anthropic-ai/claude-code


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

### Set up shell stuff

RUN sudo apt-get install -y zsh git fonts-font-awesome wget

# Uses "Spaceship" theme with some customization. Uses some bundled plugins and installs some more from github
RUN sh -c "$(wget -O- https://github.com/deluan/zsh-in-docker/releases/download/v1.2.1/zsh-in-docker.sh)" -- \
    -t https://github.com/denysdovhan/spaceship-prompt \
    -a 'SPACESHIP_PROMPT_ADD_NEWLINE="false"' \
    -a 'SPACESHIP_PROMPT_SEPARATE_LINE="false"' \
    -p git \
    -p ssh-agent \
    -p https://github.com/zsh-users/zsh-autosuggestions \
    -p https://github.com/zsh-users/zsh-completions

#### USER MODE THINGs
RUN claude config set --global installMethod global