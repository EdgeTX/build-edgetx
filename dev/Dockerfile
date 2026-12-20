ARG OS_CODENAME=jammy
ARG QT_VERSION=6.9.3
ARG QT_IMAGE=ghcr.io/edgetx/edgetx-qt
ARG GCC_ARM_VERSION=14.2.rel1

FROM ${QT_IMAGE}:qt-${QT_VERSION} AS edgetx-qt

FROM ubuntu:${OS_CODENAME} AS base

# Redeclare ARGs after FROM
ARG OS_CODENAME
ARG DEBIAN_FRONTEND=noninteractive
ARG NODE_VERSION=20.x
ARG QT_VERSION

ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8

# Setup package repositories in a separate layer for better caching
RUN apt-get update && \
    apt-get install --yes --no-install-recommends \
        software-properties-common \
        gpg \
        gpg-agent \
        wget \
        ca-certificates && \
    mkdir -p /etc/apt/keyrings && \
    # Set up Kitware repository
    wget -O - https://apt.kitware.com/keys/kitware-archive-latest.asc 2>/dev/null | \
    gpg --dearmor - | tee /etc/apt/keyrings/kitware-archive-keyring.gpg >/dev/null && \
    echo "deb [signed-by=/etc/apt/keyrings/kitware-archive-keyring.gpg] https://apt.kitware.com/ubuntu/ ${OS_CODENAME} main" | \
    tee /etc/apt/sources.list.d/kitware.list >/dev/null && \
    # Set up NodeSource repository
    wget -O - https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key 2>/dev/null | \
    gpg --dearmor - | tee /etc/apt/keyrings/nodesource.gpg >/dev/null && \
    echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_${NODE_VERSION} nodistro main" | \
    tee /etc/apt/sources.list.d/nodesource.list >/dev/null && \
    # Set up GitHub CLI repository
    wget -nv -O /etc/apt/keyrings/githubcli-archive-keyring.gpg \
        https://cli.github.com/packages/githubcli-archive-keyring.gpg && \
    chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | \
    tee /etc/apt/sources.list.d/github-cli.list >/dev/null && \
    # Set up Git PPA
    add-apt-repository ppa:git-core/ppa --yes && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Install system packages
RUN apt-get update && \
    apt-get install --yes --no-install-recommends \
        build-essential \
        dumb-init \
        libclang-dev \
        cmake \
        kitware-archive-keyring \
        git \
        gh \
        zip \
        unzip \
        file \
        python3-dev \
        gawk \
        # For generating sim_string_list.h from string_list.h
        m4 \
        # For font generation and cfn sorting
        nodejs \
        # For tools/convert-gfx.py: rsvg-convert renders the colorlcd icons.
        # jammy ships 2.52.5, the version the committed PNGs are made with
        # (RSVG_CONVERT_VERSION in convert-gfx.py), so moving OS_CODENAME
        # changes the rendered output.
        librsvg2-bin \
        locales \
        # Install dependencies required by Qt libs
        libcups2-dev \
        libssl-dev \
        libvulkan-dev \
        # OpenGL dev headers/libs required by Qt6Gui (WrapOpenGL)
        libgl1-mesa-dev \
        # X11 extension headers (required by Qt Multimedia's FFmpeg plugin)
        libxext-dev \
        libxrandr-dev \
        libxfixes-dev \
        libxi-dev \
        # Runtime dependencies for Qt libs
        libdouble-conversion3 \
        libpcre2-16-0 \
        libpulse0 \
        # XCB platform plugin (session management)
        libsm6 \
        libice6 \
        # Wayland platform plugin
        libwayland-cursor0 \
        libwayland-egl1 \
        # GTK3 platform theme
        libgtk-3-0 \
        awesome && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Generate locales in separate layer (rarely changes)
RUN locale-gen \
        ar_SA.UTF-8 \
        zh_CN.UTF-8 \
        cs_CZ.UTF-8 \
        da_DK.UTF-8 \
        de_DE.UTF-8 \
        es_ES.UTF-8 \
        en_US.UTF-8 \
        fi_FI.UTF-8 \
        fr_FR.UTF-8 \
        he_IL.UTF-8 \
        it_IT.UTF-8 \
        ja_JP.UTF-8 \
        ko_KR.UTF-8 \
        nl_NL.UTF-8 \
        pl_PL.UTF-8 \
        pt_PT.UTF-8 \
        ru_RU.UTF-8 \
        sv_SE.UTF-8 \
        sk_SK.UTF-8 \
        th_TH.UTF-8 \
        zh_TW.UTF-8 \
        uk_UA.UTF-8

# Install global npm packages
RUN npm i lv_font_conv -g && npm cache clean --force

# Python packages installation
COPY --from=ghcr.io/astral-sh/uv:0.8.24 /uv /uvx /bin/
ENV VIRTUAL_ENV=/opt/venv
RUN uv venv \
        --python-preference system --no-python-downloads \
        ${VIRTUAL_ENV} && \
    uv pip install --no-cache \
        asciitree \
        clang \
        jinja2 \
        pillow \
        lz4 \
        pyelftools \
        pydantic \
        rich
# Add venv to PATH
ENV PATH="$VIRTUAL_ENV/bin:$PATH"

# Separate SDL2 build stage - gets cached unless SDL2 source changes
FROM base AS sdl2-builder
# Latest SDL2 release (the PPA this replaced shipped a 2.32.11 dev snapshot)
ARG SDL2_TAG=release-2.32.10
# Headers for SDL's audio/video/input backends. SDL dlopen()s these at runtime,
# so only the build stage needs the -dev packages.
RUN apt-get update && \
    apt-get install --yes --no-install-recommends \
        libasound2-dev \
        libpulse-dev \
        libpipewire-0.3-dev \
        libxcursor-dev \
        libxss-dev \
        libwayland-dev \
        libxkbcommon-dev \
        libegl1-mesa-dev \
        libdrm-dev \
        libgbm-dev \
        libudev-dev \
        libdbus-1-dev && \
    apt-get clean && rm -rf /var/lib/apt/lists/*
RUN git clone https://github.com/libsdl-org/SDL.git --depth 1 --branch ${SDL2_TAG} && \
    cd SDL && \
    mkdir build && \
    cd build && \
    ../configure --disable-static --enable-shared && \
    make -j$(nproc) && \
    make install DESTDIR=/sdl2-install && \
    # Fail the build if a backend Companion/simulator relies on was not detected
    for define in SDL_AUDIO_DRIVER_PULSEAUDIO SDL_AUDIO_DRIVER_PIPEWIRE SDL_AUDIO_DRIVER_ALSA \
                  SDL_VIDEO_DRIVER_X11 SDL_VIDEO_DRIVER_WAYLAND HAVE_LIBUDEV_H; do \
        grep -q "#define ${define} 1" /sdl2-install/usr/local/include/SDL2/SDL_config.h || \
            { echo "SDL2 built without ${define}"; exit 1; }; \
    done && \
    # Clean up build artifacts to reduce layer size
    cd ../.. && rm -rf SDL

# Main base stage with SDL2 installed
FROM base AS base-with-sdl2
COPY --from=sdl2-builder /sdl2-install /
RUN ldconfig

# Copy prebuilt Qt from dedicated Qt image
COPY --from=edgetx-qt /opt/qt /opt/qt

# Set up Qt environment variables
ENV QT_INSTALL_DIR=/opt/qt
ENV QT_BASE_DIR=${QT_INSTALL_DIR}/${QT_VERSION}/gcc_64
ENV PATH=${QT_BASE_DIR}/bin:$PATH
ENV QT_PLUGIN_PATH=${QT_BASE_DIR}/plugins/
ENV QML_IMPORT_PATH=${QT_BASE_DIR}/qml/
ENV QML2_IMPORT_PATH=${QT_BASE_DIR}/qml/
ENV LD_LIBRARY_PATH=${QT_BASE_DIR}/lib
ENV PKG_CONFIG_PATH=${QT_BASE_DIR}/lib/pkgconfig

FROM base-with-sdl2 AS base-amd64
ARG GCC_ARM_VERSION
ENV GCC_ARM_ARCH=x86_64
# Download ARM toolchain
RUN wget --quiet https://developer.arm.com/-/media/Files/downloads/gnu/${GCC_ARM_VERSION}/binrel/arm-gnu-toolchain-${GCC_ARM_VERSION}-${GCC_ARM_ARCH}-arm-none-eabi.tar.xz -O /tmp/gcc-arm.tar.xz && \
    tar -xJ -C /opt -f /tmp/gcc-arm.tar.xz && \
    rm /tmp/gcc-arm.tar.xz

FROM base-with-sdl2 AS base-arm64
ARG GCC_ARM_VERSION
ENV GCC_ARM_ARCH=aarch64
# Download ARM toolchain
RUN wget --quiet https://developer.arm.com/-/media/Files/downloads/gnu/${GCC_ARM_VERSION}/binrel/arm-gnu-toolchain-${GCC_ARM_VERSION}-${GCC_ARM_ARCH}-arm-none-eabi.tar.xz -O /tmp/gcc-arm.tar.xz && \
    tar -xJ -C /opt -f /tmp/gcc-arm.tar.xz && \
    rm /tmp/gcc-arm.tar.xz

# Compatibility aliases for non-buildx tools that use uname-style arch names
FROM base-amd64 AS base-x86_64
FROM base-arm64 AS base-aarch64

# Finishing up
ARG TARGETARCH

FROM base-${TARGETARCH} AS final

ARG GCC_ARM_VERSION
ENV PATH=/opt/arm-gnu-toolchain-${GCC_ARM_VERSION}-${GCC_ARM_ARCH}-arm-none-eabi/bin/:${PATH}
ENV ASAN_OPTIONS="detect_leaks=0"

# Install just - runs the Justfile codegen recipes (see edgetx/Justfile)
ARG JUST_VERSION=1.59.0
RUN wget --quiet -O - https://github.com/casey/just/releases/download/${JUST_VERSION}/just-${JUST_VERSION}-${GCC_ARM_ARCH}-unknown-linux-musl.tar.gz \
    | tar -xz -C /usr/local/bin just

VOLUME ["/src"]
ENTRYPOINT ["/usr/bin/dumb-init", "--"]
