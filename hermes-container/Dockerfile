FROM nousresearch/hermes-agent:latest

USER root
WORKDIR /opt/hermes

RUN sed -i.bak 's|http://deb.debian.org|https://mirrors.tuna.tsinghua.edu.cn|g' /etc/apt/sources.list.d/*.sources \
    && apt-get update \
    && rm -rf /var/lib/apt/lists/* \
    && uv pip install --no-cache-dir \
        -i https://pypi.tuna.tsinghua.edu.cn/simple \
        --trusted-host pypi.tuna.tsinghua.edu.cn \
        aiohttp \
        httpx \
    && chown -R hermes:hermes /opt/hermes/ui-tui \
    && echo 'export PATH="/opt/hermes/.venv/bin:$PATH"' >> /root/.bashrc \
    && mkdir -p /home/hermes && echo 'export PATH="/opt/hermes/.venv/bin:$PATH"' >> /home/hermes/.bashrc
