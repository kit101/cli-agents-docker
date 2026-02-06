ARG BASE_TAG=latest
FROM kit101z/agent-base:${BASE_TAG}
ARG NODE_MAJOR_VERSION=20
RUN curl -fsSL https://deb.nodesource.com/setup_${NODE_MAJOR_VERSION}.x | bash -
RUN apt install -y nodejs
# RUN curl -qL https://www.npmjs.com/install.sh | npm_install=9.6.7 bash

ARG QWEN_CODE_VERSION=latest
RUN npm install -g @qwen-code/qwen-code@${QWEN_CODE_VERSION} --registry=https://registry.npmmirror.com
RUN qwen -v 
