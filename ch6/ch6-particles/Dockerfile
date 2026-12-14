FROM rust:latest

RUN apt-get update && apt-get install -y \
    libx11-dev \
    libxcursor-dev \
    libxrandr-dev \
    libxi-dev \
    libgl1-mesa-dev \
    && rm -rf /var/lib/apt/lists/*


WORKDIR /opt/particles
COPY . .
RUN rm -f Cargo.lock
RUN cargo build
CMD ["./target/debug/ch6-particles"]
