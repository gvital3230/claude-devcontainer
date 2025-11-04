FROM node:20

ARG TARGETARCH

ARG TZ
ENV TZ="$TZ"

ARG CLAUDE_CODE_VERSION=latest

# Install basic development tools and iptables/ipset
RUN apt-get update && apt-get install -y --no-install-recommends \
  less \
  git \
  procps \
  sudo \
  fzf \
  zsh \
  man-db \
  unzip \
  gnupg2 \
  gh \
  iptables \
  ipset \
  iproute2 \
  dnsutils \
  aggregate \
  jq \
  curl \
  ca-certificates \
  ninja-build \
  gettext \
  cmake \
  build-essential \
  && apt-get clean && rm -rf /var/lib/apt/lists/*

# install latest neovim from source
RUN git clone --depth 1 --branch stable https://github.com/neovim/neovim /neovim
WORKDIR /neovim
RUN make CMAKE_BUILD_TYPE=Release
RUN make install

# Install lazygit
RUN case "$TARGETARCH" in \
  amd64) ARCH="x86_64" ;; \
  arm64) ARCH="arm64" ;; \
  armv7|arm) ARCH="armv6" ;; \
  *) echo "Unsupported architecture: $TARGETARCH" && exit 1 ;; \
  esac && \
  VERSION=$(curl -s "https://api.github.com/repos/jesseduffield/lazygit/releases/latest" | jq -r '.tag_name | ltrimstr("v")') && \
  curl -Lo lazygit.tar.gz "https://github.com/jesseduffield/lazygit/releases/latest/download/lazygit_${VERSION}_Linux_${ARCH}.tar.gz" && \
  tar xf lazygit.tar.gz lazygit && \
  install lazygit /usr/local/bin && \
  rm lazygit.tar.gz lazygit

# Install ripgrep
RUN set -x && case "$TARGETARCH" in \
  amd64) ARCH="x86_64"; LIBC="musl" ;; \
  arm64) ARCH="aarch64"; LIBC="gnu" ;; \
  armv7|arm) ARCH="arm"; LIBC="musl" ;; \
  *) echo "Unsupported architecture: $TARGETARCH" && exit 1 ;; \
  esac && \
  VERSION=$(curl -s "https://api.github.com/repos/BurntSushi/ripgrep/releases/latest" | jq -r '.tag_name') && \
  curl -Lo ripgrep.tar.gz "https://github.com/BurntSushi/ripgrep/releases/download/${VERSION}/ripgrep-${VERSION}-${ARCH}-unknown-linux-${LIBC}.tar.gz" && \
  tar xf ripgrep.tar.gz --strip-components=1 && \
  install rg /usr/local/bin && \
  rm -rf ripgrep.tar.gz ripgrep-*

# Install fd
RUN set -x && case "$TARGETARCH" in \
  amd64) ARCH="x86_64"; LIBC="musl" ;; \
  arm64) ARCH="aarch64"; LIBC="gnu" ;; \
  armv7|arm) ARCH="arm"; LIBC="musl" ;; \
  *) echo "Unsupported architecture: $TARGETARCH" && exit 1 ;; \
  esac && \
  VERSION=$(curl -s "https://api.github.com/repos/sharkdp/fd/releases/latest" | jq -r '.tag_name') && \
  curl -Lo fd.tar.gz "https://github.com/sharkdp/fd/releases/download/${VERSION}/fd-${VERSION}-${ARCH}-unknown-linux-${LIBC}.tar.gz" && \
  tar xf fd.tar.gz --strip-components=1 && \
  install fd /usr/local/bin && \
  rm -rf fd.tar.gz fd-*


ARG USERNAME=node
ARG USER_UID=1000
ARG USER_GID=1000

# Create default user with specific UID/GID
RUN if id -u ${USERNAME} > /dev/null 2>&1; then \
  usermod -u $USER_UID -g $USER_GID ${USERNAME}; \
  else \
  groupadd --gid $USER_GID ${USERNAME} && \
  useradd --uid $USER_UID --gid $USER_GID -m -s /bin/bash ${USERNAME}; \
  fi && \
  chown -R ${USERNAME}:${USERNAME} /home/${USERNAME}

# Ensure default default user has access to /usr/local/share
RUN mkdir -p /usr/local/share/npm-global && \
  chown -R ${USERNAME}:${USERNAME} /usr/local/share

# Persist bash history.
RUN SNIPPET="export PROMPT_COMMAND='history -a' && export HISTFILE=/commandhistory/.bash_history" \
  && mkdir /commandhistory \
  && touch /commandhistory/.bash_history \
  && chown -R $USERNAME /commandhistory

# Set `DEVCONTAINER` environment variable to help with orientation
ENV DEVCONTAINER=true

# Create workspace and config directories and set permissions
RUN mkdir -p /workspace /home/${USERNAME}/.claude && \
  chown -R ${USERNAME}:${USERNAME} /workspace /home/${USERNAME}/.claude

WORKDIR /workspace

ARG GIT_DELTA_VERSION=0.18.2
RUN ARCH=$(dpkg --print-architecture) && \
  wget "https://github.com/dandavison/delta/releases/download/${GIT_DELTA_VERSION}/git-delta_${GIT_DELTA_VERSION}_${ARCH}.deb" && \
  sudo dpkg -i "git-delta_${GIT_DELTA_VERSION}_${ARCH}.deb" && \
  rm "git-delta_${GIT_DELTA_VERSION}_${ARCH}.deb"

# Set up non-root user
USER ${USERNAME}

# Install global packages
ENV NPM_CONFIG_PREFIX=/usr/local/share/npm-global
ENV PATH=$PATH:/usr/local/share/npm-global/bin

# Set the default shell to zsh rather than sh
ENV SHELL=/bin/zsh

# Set the default editor and visual
ENV EDITOR=nvim
ENV VISUAL=nvim

# Default powerline10k theme
ARG ZSH_IN_DOCKER_VERSION=1.2.0
RUN sh -c "$(wget -O- https://github.com/deluan/zsh-in-docker/releases/download/v${ZSH_IN_DOCKER_VERSION}/zsh-in-docker.sh)" -- \
  -p git \
  -p fzf \
  -a "source /usr/share/doc/fzf/examples/key-bindings.zsh" \
  -a "source /usr/share/doc/fzf/examples/completion.zsh" \
  -a "export PROMPT_COMMAND='history -a' && export HISTFILE=/commandhistory/.bash_history" \
  -a "alias vim=nvim" \
  -x

# Install Claude
RUN npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}


# Copy and set up firewall script
COPY init-firewall.sh /usr/local/bin/
USER root
RUN chmod +x /usr/local/bin/init-firewall.sh && \
  echo "${USERNAME} ALL=(root) NOPASSWD: /usr/local/bin/init-firewall.sh" > /etc/sudoers.d/${USERNAME}-firewall && \
  chmod 0440 /etc/sudoers.d/${USERNAME}-firewall
USER ${USERNAME}
