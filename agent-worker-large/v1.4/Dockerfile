# ============================================================
# General Bioinformatics Agent Sandbox
#
# Purpose:
#   - Bioinformatics coding agent / autonomous analysis sandbox
#   - Python + R
#   - Common genomics / transcriptomics / NGS tools
#   - Shell / text / JSON / table / compression utilities
#   - Build toolchain for temporary package installation
#
# No Jupyter / GUI / CUDA
# ============================================================

FROM mambaorg/micromamba:2.9.0

LABEL org.opencontainers.image.title="Bioinformatics Agent Sandbox"
LABEL org.opencontainers.image.description="General-purpose sandbox for bioinformatics AI agents"

ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    TZ=UTC \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    R_LIBS_USER=/home/mambauser/R/library

ARG MAMBA_DOCKERFILE_ACTIVATE=1


# ============================================================
# System layer
# ============================================================

USER root

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        bash \
        bash-completion \
        build-essential \
        gcc \
        g++ \
        gfortran \
        make \
        cmake \
        pkg-config \
        autoconf \
        automake \
        libtool \
        \
        git \
        git-lfs \
        curl \
        wget \
        ca-certificates \
        openssh-client \
        \
        vim \
        nano \
        less \
        tree \
        file \
        which \
        procps \
        lsof \
        time \
        \
        jq \
        ripgrep \
        fd-find \
        parallel \
        rsync \
        \
        gzip \
        bzip2 \
        xz-utils \
        zip \
        unzip \
        pigz \
        \
        sqlite3 \
        \
        libcurl4-openssl-dev \
        libssl-dev \
        libxml2-dev \
        libgit2-dev \
        libbz2-dev \
        liblzma-dev \
        zlib1g-dev \
        libzstd-dev \
        libncurses-dev \
        libreadline-dev \
        libffi-dev \
        libsqlite3-dev \
        libhdf5-dev \
        libglpk-dev \
        libgsl-dev \
        \
        libfontconfig1-dev \
        libfreetype6-dev \
        libharfbuzz-dev \
        libfribidi-dev \
        libpng-dev \
        libjpeg-dev \
        libtiff-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*


# Debian calls fd "fdfind"; expose the more common command name.
RUN ln -sf /usr/bin/fdfind /usr/local/bin/fd


# ============================================================
# Conda / Bioinformatics layer
# ============================================================

USER $MAMBA_USER

RUN micromamba install -y -n base \
    -c conda-forge \
    -c bioconda \
    --strict-channel-priority \
    \
    # --------------------------------------------------------
    # Runtime / languages
    # --------------------------------------------------------
    python=3.11 \
    pip \
    setuptools \
    wheel \
    uv \
    \
    r-base=4.4 \
    r-biocmanager \
    \
    openjdk=17 \
    perl \
    \
    # --------------------------------------------------------
    # General data / scientific Python
    # --------------------------------------------------------
    numpy=1.26.4 \
    scipy \
    pandas \
    polars \
    pyarrow \
    h5py \
    pytables \
    zarr \
    xarray \
    \
    scikit-learn \
    statsmodels \
    numba \
    joblib \
    \
    matplotlib \
    seaborn \
    \
    networkx \
    python-igraph \
    \
    openpyxl \
    xlsxwriter \
    \
    pyyaml \
    toml \
    requests \
    httpx \
    beautifulsoup4 \
    lxml \
    \
    click \
    typer \
    pydantic \
    tqdm \
    rich \
    \
    duckdb \
    sqlalchemy \
    \
    # --------------------------------------------------------
    # Python bioinformatics
    # --------------------------------------------------------
    biopython \
    pysam \
    pybedtools \
    pyfaidx \
    intervaltree \
    gffutils \
    cyvcf2 \
    \
    # --------------------------------------------------------
    # Single-cell Python
    # --------------------------------------------------------
    anndata \
    scanpy \
    "umap-learn<0.6" \
    leidenalg \
    loompy \
    \
    # --------------------------------------------------------
    # Core R ecosystem
    # --------------------------------------------------------
    r-tidyverse \
    r-data.table \
    r-matrix \
    r-arrow \
    \
    r-jsonlite \
    r-yaml \
    r-optparse \
    r-argparse \
    \
    r-ggplot2 \
    r-ggrepel \
    r-pheatmap \
    r-rcolorbrewer \
    r-patchwork \
    r-cowplot \
    \
    r-remotes \
    \
    # --------------------------------------------------------
    # R / Bioconductor
    # --------------------------------------------------------
    bioconductor-biobase \
    bioconductor-biocgenerics \
    bioconductor-s4vectors \
    bioconductor-iranges \
    bioconductor-genomicranges \
    bioconductor-genomeinfodb \
    bioconductor-biostrings \
    bioconductor-annotationdbi \
    \
    bioconductor-rsamtools \
    bioconductor-rtracklayer \
    bioconductor-genomicalignments \
    \
    bioconductor-summarizedexperiment \
    bioconductor-singlecellexperiment \
    \
    bioconductor-deseq2 \
    bioconductor-edger \
    bioconductor-limma \
    bioconductor-tximport \
    \
    bioconductor-complexheatmap \
    bioconductor-clusterprofiler \
    \
    # --------------------------------------------------------
    # FASTA / FASTQ
    # --------------------------------------------------------
    seqkit \
    seqtk \
    fastqc \
    multiqc \
    fastp \
    cutadapt \
    trim-galore \
    \
    # --------------------------------------------------------
    # Alignment
    # --------------------------------------------------------
    bwa \
    bwa-mem2 \
    bowtie2 \
    minimap2 \
    \
    # --------------------------------------------------------
    # SAM / BAM / CRAM / BED / VCF
    # --------------------------------------------------------
    samtools \
    bcftools \
    htslib \
    bedtools \
    bedops \
    vcftools \
    tabix \
    mosdepth \
    \
    # --------------------------------------------------------
    # Sequence search / annotation
    # --------------------------------------------------------
    blast \
    diamond \
    \
    # --------------------------------------------------------
    # RNA-seq
    # --------------------------------------------------------
    star \
    hisat2 \
    salmon \
    kallisto \
    subread \
    stringtie \
    htseq \
    \
    # --------------------------------------------------------
    # ChIP-seq / ATAC-seq
    # --------------------------------------------------------
    deeptools \
    macs3 \
    \
    # --------------------------------------------------------
    # Variant analysis
    # --------------------------------------------------------
    picard \
    gatk4 \
    freebayes \
    snpeff \
    plink2 \
    \
    # --------------------------------------------------------
    # Workflow / reproducibility
    # --------------------------------------------------------
    snakemake-minimal=9.27.2 \
    snakemake-interface-common=1.23.0 \
    packaging=25.0 \
    nextflow \
    boto3 \
    \
    && micromamba clean --all --yes


# ============================================================
# Agent workspace
# ============================================================

USER root

RUN mkdir -p \
        /workspace \
        /workspace/input \
        /workspace/output \
        /workspace/tmp \
        /workspace/scripts \
        /workspace/reference \
        /workspace/database \
        /home/mambauser/R/library \
    && chown -R $MAMBA_USER:$MAMBA_USER \
        /workspace \
        /home/mambauser/R


USER root

WORKDIR /workspace

ENV TMPDIR=/workspace/tmp \
    PATH=/opt/conda/bin:$PATH


# ============================================================
# Smoke tests
# ============================================================

RUN python -c "import sys, numpy, pandas, scipy, Bio, pysam, cyvcf2; print('Python:', sys.version); print('Python bioinformatics stack OK')"

RUN Rscript -e "\
library(data.table); \
library(ggplot2); \
library(DESeq2); \
library(edgeR); \
cat('R/Bioconductor environment OK\n')"

RUN samtools --version | head -n 1 && \
    bcftools --version | head -n 1 && \
    bedtools --version && \
    seqkit version && \
    fastp --version && \
    minimap2 --version



# ============================================================
# Small system additions
# ============================================================

USER root

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        graphviz \
        libgl1 \
        libglib2.0-0 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*


# ============================================================
# Conda packages
#
# Prefer conda for packages containing compiled C/C++/Fortran
# components to reduce ABI issues with numpy/scipy.
# ============================================================

USER $MAMBA_USER

ARG TARGETARCH
# Preserve the ARM64 genomics stack that passed the initial smoke tests.
# Explicit requests prevent libmamba from silently dropping these packages
# while solving the second (ML/imaging) transaction.
RUN arm_genomics_specs=""; \
    if [ "$TARGETARCH" = "arm64" ]; then \
        arm_genomics_specs="htslib=1.20 cyvcf2=0.31.0 freebayes=1.3.8 stringtie=2.2.3 tabixpp=1.1.2 pyarrow=21.0.0"; \
    fi; \
    micromamba install -y -n base \
    -c conda-forge \
    -c bioconda \
    --strict-channel-priority \
    $arm_genomics_specs \
    \
    # --------------------------------------------------------
    # Keep the compiled scientific stack on NumPy 1.x.
    # --------------------------------------------------------
    numpy=1.26.4 \
    "umap-learn<0.6" \
    "ml_dtypes<0.6" \
    snakemake-minimal=9.27.2 \
    snakemake-interface-common=1.23.0 \
    packaging=25.0 \
    \
    # --------------------------------------------------------
    # Classical machine learning
    # --------------------------------------------------------
    xgboost \
    lightgbm \
    catboost \
    imbalanced-learn \
    shap \
    \
    # --------------------------------------------------------
    # Hyperparameter optimization
    # --------------------------------------------------------
    optuna \
    \
    # --------------------------------------------------------
    # Statistics / clinical research
    # --------------------------------------------------------
    lifelines \
    scikit-survival \
    pingouin=0.5.5 \
    scikit-posthocs \
    pymc \
    arviz \
    pyreadstat \
    \
    # --------------------------------------------------------
    # Scientific / optimization
    # --------------------------------------------------------
    sympy \
    cvxpy \
    \
    # --------------------------------------------------------
    # Image processing / medical imaging
    # --------------------------------------------------------
    scikit-image \
    nibabel \
    pydicom \
    simpleitk \
    imageio \
    tifffile \
    \
    # --------------------------------------------------------
    # Genomics Python utilities
    # --------------------------------------------------------
    pybigwig \
    pyranges=0.1.4 \
    cooler \
    cooltools \
    gseapy \
    \
    # --------------------------------------------------------
    # Large / parallel datasets
    # --------------------------------------------------------
    dask \
    distributed \
    \
    # --------------------------------------------------------
    # Model interchange / inference
    # --------------------------------------------------------
    onnx \
    onnxruntime \
    \
    # --------------------------------------------------------
    # R <-> Python
    # --------------------------------------------------------
    rpy2 \
    \
    # --------------------------------------------------------
    # Visualization / model graphs
    # --------------------------------------------------------
    graphviz \
    python-graphviz \
    \
    && micromamba clean --all --yes

# Fail immediately if the second Conda transaction removed core tools.
RUN if [ "$TARGETARCH" = "arm64" ]; then \
        /opt/conda/bin/python -c "import numpy, pandas, scipy, cyvcf2, pysam, scanpy; from pathlib import Path; assert numpy.__version__ == '1.26.4'; assert all(any(Path('/opt/conda/conda-meta').glob(p+'-*.json')) for p in ('cyvcf2','freebayes','stringtie','tabixpp','htslib')); print('ARM64 genomics packages retained')" && \
        freebayes --version && stringtie --version && samtools --version && bcftools --version; \
    fi


# ============================================================
# Pip dependencies: install only after all Conda transactions.
# Keep NumPy stable across all pip install steps, including the
# later document/OCR packages. Never uninstall the Conda NumPy.
# ============================================================

RUN printf '%s\n' \
    'numpy==1.26.4' \
    'pydeseq2==0.4.12' \
    'umap-learn<0.6' \
    'ml-dtypes<0.6' \
    'pyranges==0.1.4' \
    'pingouin==0.5.5' \
    'pyjpegls==1.4.0' \
    'imagecodecs==2024.6.1' \
    'packaging==25.0' \
    'snakemake==9.27.2' \
    'snakemake-interface-common==1.23.0' \
    > /tmp/agent-worker-constraints.txt

# ARM64: retain the working Conda PyArrow 21 binary and compatible HF stack.
# Datasets 5.1+ requires PyArrow >=24; Transformers 5.25 requires Hub >=2.4.
RUN if [ "$TARGETARCH" = "arm64" ]; then \
        printf '%s\n' 'pyarrow==21.0.0' 'datasets==5.0.0' 'transformers==5.24.1' 'huggingface-hub==1.31.0' >> /tmp/agent-worker-constraints.txt; \
    fi

RUN /opt/conda/bin/python -m pip install --no-cache-dir \
    -c /tmp/agent-worker-constraints.txt \
    "packaging==25.0" \
    pydeseq2 \
    scrublet \
    harmonypy

# ============================================================
# PyTorch CPU
#
# Explicit CPU wheels prevent accidentally pulling CUDA
# runtimes into this image.
# ============================================================

RUN /opt/conda/bin/python -m pip install --no-cache-dir \
    -c /tmp/agent-worker-constraints.txt \
    --index-url https://download.pytorch.org/whl/cpu \
    torch \
    torchvision \
    torchaudio


# ============================================================
# Python research / model reproduction layer
# ============================================================

RUN /opt/conda/bin/python -m pip install --no-cache-dir \
    -c /tmp/agent-worker-constraints.txt \
    \
    # --------------------------------------------------------
    # PyTorch ecosystem
    # --------------------------------------------------------
    lightning \
    torchmetrics \
    torchinfo \
    einops \
    timm \
    captum \
    \
    # --------------------------------------------------------
    # Medical imaging
    # --------------------------------------------------------
    monai \
    torchio \
    dicom2nifti \
    highdicom \
    \
    # --------------------------------------------------------
    # Transformer / biomedical NLP foundation
    # --------------------------------------------------------
    "transformers>=4.40" \
    "datasets>=2.19" \
    evaluate \
    accelerate \
    sentencepiece \
    safetensors \
    \
    # --------------------------------------------------------
    # Clinical / statistical utilities
    # --------------------------------------------------------
    tableone \
    lime \
    \
    # --------------------------------------------------------
    # Deep survival analysis
    # --------------------------------------------------------
    pycox \
    torchtuples \
    \
    # --------------------------------------------------------
    # Configuration / reproducibility
    # --------------------------------------------------------
    hydra-core \
    omegaconf \
    \
    # --------------------------------------------------------
    # Experiment tracking
    #
    # skinny avoids pulling an unnecessarily large serving stack
    # --------------------------------------------------------
    mlflow-skinny \
    \
    # --------------------------------------------------------
    # Serialization / utilities frequently used by papers
    # --------------------------------------------------------
    dill \
    cloudpickle \
    jsonlines

# Verify Arrow and the Hugging Face dataset stack before other tests.
RUN if [ "$TARGETARCH" = "arm64" ]; then \
        /opt/conda/bin/python -c "import numpy, pyarrow as pa, pyarrow.parquet as pq, datasets, transformers, huggingface_hub, scanpy; assert numpy.__version__ == '1.26.4'; assert pa.__version__ == '21.0.0'; assert datasets.__version__ == '5.0.0'; table=pa.table({'value':[1,2,3]}); sink=pa.BufferOutputStream(); pq.write_table(table,sink); assert pq.read_table(pa.BufferReader(sink.getvalue())).equals(table); assert len(datasets.Dataset.from_dict({'value':[1,2,3]})) == 3; print('ARM64 Arrow/Parquet and Hugging Face dataset smoke tests OK')"; \
    fi


# ============================================================
# Dependency sanity check
# ============================================================

RUN /opt/conda/bin/python -m pip install --no-cache-dir \
    -c /tmp/agent-worker-constraints.txt \
    pyjpegls imagecodecs

# ARM64 Conda python-zlib-ng 1.0.0 reported version 0.0.0 to pip.
# Install the upstream CPython 3.11 ARM64 wheel, not the C library.
# Keep the already-validated AMD64 dependency stack unchanged.
RUN if [ "$TARGETARCH" = "arm64" ]; then \
        /opt/conda/bin/python -m pip install --no-cache-dir \
            --only-binary=:all: -c /tmp/agent-worker-constraints.txt "zlib-ng==1.0.0" && \
        /opt/conda/bin/python -c "import tempfile, pathlib; from importlib.metadata import version; from xopen import xopen; from zlib_ng import zlib_ng; assert version('zlib-ng') == '1.0.0'; data=b'FASTQ compression smoke test'; assert zlib_ng.decompress(zlib_ng.compress(data)) == data; tmp=tempfile.TemporaryDirectory(); p=pathlib.Path(tmp.name)/'test.fastq.gz'; f=xopen(str(p),'wb'); f.write(data); f.close(); f=xopen(str(p),'rb'); assert f.read()==data; f.close(); tmp.cleanup(); print('ARM64 xopen/zlib-ng compression OK')"; \
    fi

RUN snakemake --version && \
    /opt/conda/bin/python -m pip check && \
    /opt/conda/bin/python -c "import numpy, pandas, scipy, cyvcf2, pysam, scanpy, umap, ml_dtypes, pydeseq2, scrublet, harmonypy, pingouin, imagecodecs; assert numpy.__version__ == '1.26.4'; print('NumPy and bioinformatics ABI checks OK')"


# ============================================================
# Smoke tests
# ============================================================

RUN /opt/conda/bin/python -c "\
import torch; \
import xgboost; \
import lightgbm; \
import catboost; \
import shap; \
import optuna; \
import lifelines; \
import sksurv; \
print('PyTorch:', torch.__version__); \
print('CUDA available:', torch.cuda.is_available()); \
print('ML / survival stack OK')"

RUN /opt/conda/bin/python -c "\
import nibabel; \
import pydicom; \
import SimpleITK; \
import monai; \
import torchio; \
print('Medical imaging stack OK')"

RUN /opt/conda/bin/python -c "\
import transformers; \
import datasets; \
import accelerate; \
print('Transformers:', transformers.__version__); \
print('NLP stack OK')"

RUN /opt/conda/bin/python -c "\
import pyBigWig; \
import pyranges; \
import cooler; \
import gseapy; \
print('Genomics Python stack OK')"

RUN /opt/conda/bin/python -c "\
import rpy2; \
print('rpy2 OK')"


# ============================================================
# Runtime
# ============================================================
USER root

RUN /opt/conda/bin/python -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        git curl wget aria2 ca-certificates \
        tesseract-ocr tesseract-ocr-eng tesseract-ocr-chi-sim \
        poppler-utils 

# 科学计算栈基础 + OCR 工具
RUN /opt/conda/bin/python -m pip install -c /tmp/agent-worker-constraints.txt pypdf pdfplumber PyMuPDF pytesseract pdf2image

# HuggingFace 镜像
ENV HF_ENDPOINT=https://hf-mirror.com

USER root

WORKDIR /workspace

ENV TMPDIR=/workspace/tmp \
    PATH=/opt/conda/bin:$PATH \
    TOKENIZERS_PARALLELISM=false


RUN apt-get update \
 && apt-get install -y --no-install-recommends \
        poppler-utils poppler-data librsvg2-bin fonts-dejavu-core fonts-noto-cjk tzdata
RUN ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime && echo 'Asia/Shanghai' > /etc/timezone

RUN pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
RUN /opt/conda/bin/python -m pip install -c /tmp/agent-worker-constraints.txt python-docx && \
    /opt/conda/bin/python -m pip check && \
    /opt/conda/bin/python -c "import numpy, cyvcf2; assert numpy.__version__ == '1.26.4'"

# ============================================================
# Default agent shell
# ============================================================

CMD ["bash"]