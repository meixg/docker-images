# Track the latest Ubuntu 24.04 image; CI builds with --pull --no-cache.
FROM ubuntu:24.04

# 1. 安装基础开发工具、Python、Go 和 GitHub CLI
#    先升级 Ubuntu 基础镜像自带的 login/passwd（shadow-utils）：基础镜像仍停留在
#    1:4.13+dfsg1-4ubuntu3.2，noble-updates/security 已发布修复 CVE-2026-150246
#    的 1:4.13+dfsg1-4ubuntu3.4，Trivy 门禁会因此失败。基础镜像更新后可移除该行。
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends --only-upgrade login passwd; \
    apt-get install -y --no-install-recommends \
    ca-certificates gnupg openssh-server sudo curl git vim wget build-essential python3 golang-go zsh tmux xz-utils jq; \
    install -d -m 0755 /etc/apt/keyrings /etc/apt/sources.list.d; \
    curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
        -o /etc/apt/keyrings/githubcli-archive-keyring.gpg; \
    echo "6084d5d7bd8e288441e0e94fc6275570895da18e6751f70f057485dc2d1a811b  /etc/apt/keyrings/githubcli-archive-keyring.gpg" \
        | sha256sum -c -; \
    chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg; \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
        > /etc/apt/sources.list.d/github-cli.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends gh; \
    gh --version; \
    mkdir -p /var/run/sshd; \
    rm -f /etc/ssh/ssh_host_*_key /etc/ssh/ssh_host_*_key.pub; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

# 2. 安装最新 cloudflared（Cloudflare 官方 APT 仓库）
RUN set -eux; \
    ARCH="$(dpkg --print-architecture)"; \
    TMP_KEY="$(mktemp)"; \
    curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg -o "${TMP_KEY}"; \
    echo "1bd95f4082b320d541bee351560fc2765aa9f9cd8efa4c9e32135e63f252721d  ${TMP_KEY}" \
        | sha256sum -c -; \
    install -D -m 0644 "${TMP_KEY}" /etc/apt/keyrings/cloudflare-main.gpg; \
    rm -f "${TMP_KEY}"; \
    echo "deb [arch=${ARCH} signed-by=/etc/apt/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main" \
        > /etc/apt/sources.list.d/cloudflared.list; \
    apt-get update; \
    apt-get install -y --no-install-recommends cloudflared; \
    cloudflared --version; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

# 3. 创建开发用户。固定 UID/GID，让 bind mount 的所有权契约保持稳定。
RUN groupadd --gid 1001 work && \
    useradd --uid 1001 --gid 1001 --create-home --home-dir /home/work --shell /bin/zsh work && \
    usermod -aG sudo work && \
    printf '%s\n' 'work ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/work && \
    chmod 0440 /etc/sudoers.d/work && \
    visudo -cf /etc/sudoers.d/work

# 4. 安装最新 oh-my-zsh
RUN git clone --depth 1 https://github.com/ohmyzsh/ohmyzsh.git /opt/oh-my-zsh && \
    rm -rf /opt/oh-my-zsh/.git

# 5. 复制配置文件
COPY .zshrc /etc/skel/.zshrc
RUN install -o work -g work -m 0644 /etc/skel/.zshrc /home/work/.zshrc

# 6. 安装最新版 Node.js 和 pnpm（官方二进制 + SHA256 校验；仅支持 amd64）
RUN set -eu; \
    ARCH="$(dpkg --print-architecture)"; \
    case "${ARCH}" in \
        amd64) NODE_ARCH="x64" ;; \
        *) echo "Unsupported architecture: ${ARCH}" >&2; exit 1 ;; \
    esac; \
    TMP_DIR="$(mktemp -d)"; \
    export GNUPGHOME="${TMP_DIR}/gnupg"; \
    mkdir -p "${GNUPGHOME}"; \
    chmod 700 "${GNUPGHOME}"; \
    # Intentionally track the latest upstream Node.js release to preserve main-branch behavior.
    NODE_BASE_URL="https://nodejs.org/dist/latest"; \
    NODE_RELEASE_KEYS_REF='b28073028e6d6855cfb53bf7fa0137599c01f967'; \
    for key in \
        5BE8A3F6C8A5C01D106C0AD820B1A390B168D356 \
        DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7 \
        CC68F5A3106FF448322E48ED27F5E38D5B0A215F \
        8FCCA13FEF1D0C2E91008E09770F7A9A5AE15600 \
        890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4 \
        C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C \
        108F52B48DB57BB0CC439B2997B01419BD92F80A \
        A363A499291CBBC940DD62E41F10027AF002F8B0; do \
        curl -fsSL "https://raw.githubusercontent.com/nodejs/release-keys/${NODE_RELEASE_KEYS_REF}/keys/${key}.asc" -o "${TMP_DIR}/${key}.asc"; \
        gpg --batch --import "${TMP_DIR}/${key}.asc"; \
    done; \
    curl -fsSL "${NODE_BASE_URL}/SHASUMS256.txt.asc" -o "${TMP_DIR}/SHASUMS256.txt.asc"; \
    gpg --batch --decrypt --output "${TMP_DIR}/SHASUMS256.txt" "${TMP_DIR}/SHASUMS256.txt.asc"; \
    NODE_TARBALL_MATCHES="$(awk '{ print $2 }' "${TMP_DIR}/SHASUMS256.txt" | grep -E "^node-v[0-9]+\\.[0-9]+\\.[0-9]+-linux-${NODE_ARCH}\\.tar\\.xz$" || true)"; \
    test -n "${NODE_TARBALL_MATCHES}" || { echo "Error: No Node.js tarball found matching pattern for ${NODE_ARCH}" >&2; exit 1; }; \
    MATCH_COUNT="$(printf '%s\n' "${NODE_TARBALL_MATCHES}" | sed '/^$/d' | wc -l)"; \
    test "${MATCH_COUNT}" -eq 1 || { echo "Error: Expected exactly one Node.js tarball, found ${MATCH_COUNT}: ${NODE_TARBALL_MATCHES}" >&2; exit 1; }; \
    NODE_TARBALL="${NODE_TARBALL_MATCHES}"; \
    NODE_SHA256="$(awk -v file="${NODE_TARBALL}" '$2 == file { print $1 }' "${TMP_DIR}/SHASUMS256.txt")"; \
    test -n "${NODE_SHA256}" || { echo "Error: SHA256 checksum not found for ${NODE_TARBALL}" >&2; exit 1; }; \
    curl -fsSL "${NODE_BASE_URL}/${NODE_TARBALL}" -o "${TMP_DIR}/${NODE_TARBALL}"; \
    echo "${NODE_SHA256}  ${TMP_DIR}/${NODE_TARBALL}" | sha256sum -c -; \
    tar -xJf "${TMP_DIR}/${NODE_TARBALL}" -C /usr/local --strip-components=1 --no-same-owner; \
    gpgconf --kill all; \
    rm -rf "${TMP_DIR}"; \
    node -v && \
    npm -v

# 7. 安装 Codex、OpenCode、Pi、Google Workspace CLI 和 Cloudflare CLI（cf；包提供 `cf` 与 `cloudflare` 两个等价命令）
#    pnpm 下限为 12.27.0：首个捆绑 node-tar 8.x 的版本，修复 Trivy 门禁报出的 node-tar
#    高危漏洞；`latest`（12.26.0）仍捆绑有漏洞的 7.5.24。下限之上仍跟随最新发布版本。
#    cf 单独安装到 /opt/cf 并使用 npm overrides 把传递依赖 ws 固定到 8.23.4：
#    cf 依赖的 miniflare 精确锁定 ws 8.23.1，而 Trivy 门禁要求修复后的 8.23.4。
#    全局 npm 安装不支持命令行 overrides，因此建立最小 package.json 后按 prefix
#    安装，再把 cf/cloudflare 两个命令链接到 /usr/local/bin。
RUN npm install -g npm@latest 'pnpm@>=12.27.0' @openai/codex opencode-ai @googleworkspace/gwscli && \
    npm install -g --ignore-scripts @earendil-works/pi-coding-agent && \
    install -d -m 0755 /opt/cf && \
    printf '%s\n' '{"private":true,"dependencies":{"cf":"latest"},"overrides":{"ws":"8.23.4"}}' > /opt/cf/package.json && \
    npm install --prefix /opt/cf && \
    ln -s /opt/cf/node_modules/.bin/cf /usr/local/bin/cf && \
    ln -s /opt/cf/node_modules/.bin/cloudflare /usr/local/bin/cloudflare && \
    npm --version && \
    pnpm --version && \
    codex --version && \
    pi --version && \
    opencode --version && \
    gwscli --version && \
    cf --version && \
    cloudflare --version && \
    npm cache clean --force

# 8. 安装 QQ 邮箱 Agently CLI 和 agently-mail skill
#    `agently-cli` 从 npm 安装，全局命令位于 /usr/local/bin。
#    skill 通过官方 `npx skills add` 安装。部署时 /home/work 常被 bind mount
#    覆盖，所以先把 skill 副本放到系统目录 /opt/agent-skills，再在镜像内链接到
#    /home/work/.agents/skills；entrypoint 启动时会把系统 skill 补链到挂载后的
#    home，且不覆盖用户已有的同名 skill。skill 内容经 HTTPS 从
#    https://agent.qq.com 的 well-known 端点获取，遵循与 npm 全局包相同的
#    HTTPS 信任模型；CI 使用 --pull --no-cache，每次构建重新获取最新版本。
RUN set -eux; \
    npm install -g @tencent-qqmail/agently-cli; \
    agently-cli --version; \
    staging="$(mktemp -d)"; \
    HOME="${staging}" npm_config_cache="${staging}/npm-cache" \
        npx --yes skills add https://agent.qq.com --skill agently-mail -g -y; \
    test -f "${staging}/.agents/skills/agently-mail/SKILL.md"; \
    install -d -m 0755 /opt/agent-skills; \
    cp -a "${staging}/.agents/skills/agently-mail" /opt/agent-skills/agently-mail; \
    rm -rf "${staging}"; \
    install -d -o work -g work -m 0755 /home/work/.agents /home/work/.agents/skills; \
    ln -s /opt/agent-skills/agently-mail /home/work/.agents/skills/agently-mail; \
    chown -h work:work /home/work/.agents/skills/agently-mail; \
    npm cache clean --force

# 9. 安装 Nexus CLI（Fireworks AI，https://nexus.fireworks.ai）
#    官方安装器把 CLI 放到 $HOME/.nexus/cli、launcher 放到 $HOME/.local/bin，
#    并在 shell 配置里追加 PATH。本镜像部署时 /home/work 常被 bind mount 覆盖，
#    所以改用 staging HOME 安装后把 CLI 移到系统目录 /opt/nexus/cli，并在
#    /usr/local/bin 放置 launcher（与其它全局 CLI 一致）。用户级配置与密钥
#    仍写入运行时的 $HOME/.nexus，随 bind mount 持久化。
#    安装器通过 HTTPS 拉取 install.sh，并从 GitHub 下载按 commit SHA 固定
#    的最新 release tarball；没有独立校验和，遵循与 npm 全局包相同的
#    HTTPS 信任模型。CI 使用 --pull --no-cache，每次构建重新获取最新版本。
#    安装器默认用 api.github.com 查 tag 的 commit SHA 和下载 tarball，但未认证
#    的 API 请求按 IP 限流，GitHub Actions runner 共享 IP 会收到 HTTP 422 导致
#    构建失败。这里改为从 releases/latest 的跳转解析最新 tag、用 git ls-remote
#    解析 commit SHA，并通过 codeload.github.com 下载该 SHA 的 tarball
#    （NEXUS_TARBALL_URL），保持同样的 SHA 固定语义，不依赖 API 配额。
RUN set -eux; \
    staging="$(mktemp -d)"; \
    export HOME="${staging}"; \
    export SHELL=/bin/zsh; \
    curl -fsSL --retry 3 --retry-delay 5 https://nexus.fireworks.ai/install.sh -o "${staging}/install.sh"; \
    tag="$(curl -fsS -I -o /dev/null --retry 3 --retry-delay 5 --connect-timeout 15 --max-time 60 \
        -w '%{redirect_url}' https://github.com/fw-ai-external/nexus-cli/releases/latest \
        | sed -n 's#.*/releases/tag/##p')"; \
    test -n "${tag}"; \
    sha="$(git ls-remote https://github.com/fw-ai-external/nexus-cli.git "refs/tags/${tag}^{}" | cut -f1)"; \
    test -n "${sha}" || sha="$(git ls-remote https://github.com/fw-ai-external/nexus-cli.git "refs/tags/${tag}" | cut -f1)"; \
    test -n "${sha}"; \
    installed=0; \
    for attempt in 1 2 3; do \
        if NEXUS_TARBALL_URL="https://codeload.github.com/fw-ai-external/nexus-cli/tar.gz/${sha}" \
            bash "${staging}/install.sh"; then installed=1; break; fi; \
        sleep 10; \
    done; \
    test "${installed}" = 1; \
    install -d -m 0755 /opt/nexus; \
    mv "${staging}/.nexus/cli" /opt/nexus/cli; \
    sed "s#${staging}/.nexus/cli#/opt/nexus/cli#g" \
        "${staging}/.local/bin/nexus" > /usr/local/bin/nexus; \
    chmod 0755 /usr/local/bin/nexus; \
    rm -rf "${staging}"; \
    HOME=/root nexus --version

# 10. 配置 SSH 安全加固
COPY sshd_config.d/10-hardening.conf /etc/ssh/sshd_config.d/
RUN mkdir -p /home/work/.ssh && \
    chown -R work:work /home/work/.ssh && \
    chmod 700 /home/work/.ssh && \
    chmod 644 /etc/ssh/sshd_config.d/10-hardening.conf

# 11. 复制启动脚本
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

EXPOSE 22
ENTRYPOINT ["/entrypoint.sh"]
