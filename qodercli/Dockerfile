ARG BASE_TAG=latest
FROM kit101z/agent-base:${BASE_TAG}

ENV PATH=$PATH:/root/.local/bin

ARG QWEN_CODE_VERSION=latest
RUN curl -fsSL https://qoder.com/install | bash
RUN qodercli -v
