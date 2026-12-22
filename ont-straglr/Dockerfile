FROM mambaorg/micromamba:1.5.10-noble

COPY --chown=$MAMBA_USER:$MAMBA_USER conda.yml /tmp/conda.yml

RUN micromamba install -y -n base -f /tmp/conda.yml \
    && micromamba install -y -n base conda-forge::procps-ng \
    && micromamba env export --name base --explicit > environment.lock \
    && echo ">> CONDA_LOCK_START" \
    && cat environment.lock \
    && echo "<< CONDA_LOCK_END" \
    && micromamba clean -a -y

USER root

ENV PATH="$MAMBA_ROOT_PREFIX/bin:$PATH"

ARG REPO_TAG=8301b892f58204bfe1705d17fb7ddd733777fdd2

# Add the missing newline after the ##reference VCF header line
COPY reference-newline.patch /tmp/reference-newline.patch

RUN git clone https://github.com/philres/straglr.git /tmp/straglr \
    && git -C /tmp/straglr checkout ${REPO_TAG} \
    && git -C /tmp/straglr apply /tmp/reference-newline.patch \
    && pip install /tmp/straglr \
    && rm -rf /tmp/straglr /tmp/reference-newline.patch
