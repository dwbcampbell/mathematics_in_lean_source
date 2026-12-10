FROM mcr.microsoft.com/devcontainers/base:jammy

# Python is only needed to build the book itself (Sphinx); Lean does not use it.
RUN apt-get update \
    && apt-get install -y --no-install-recommends python3 python3-pip python3-venv \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

USER vscode
WORKDIR /home/vscode

# Install elan without a default toolchain; the version in `lean-toolchain`
# is downloaded automatically the first time `lake` runs in the repo.
RUN curl https://raw.githubusercontent.com/leanprover/elan/master/elan-init.sh -sSf \
    | sh -s -- -y --default-toolchain none

ENV PATH="/home/vscode/.elan/bin:/home/vscode/.local/bin:${PATH}"
