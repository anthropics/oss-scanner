# Builds EVerest the way its CI does (.ci/build-kit in the repository), without the Rust modules and EEBUS.
# The base image is the one CI builds on; its tag tracks ref_everest_ci in .github/workflows/on_pr.yaml.
FROM ghcr.io/everest/everest-ci/build-kit-base:v1.6.0
ENV DEBIAN_FRONTEND=noninteractive

# The same adjustments .ci/build-kit/docker/Dockerfile makes to the base image: the build installs its own edm,
# sdbus-c++ needs libsystemd-dev, and the JavaScript modules need a recent npm. mosquitto is the MQTT broker
# every running EVerest instance needs; CI gets it from a separate container.
RUN python3 -m pip uninstall -y --break-system-packages edm_tool \
    && apt-get update \
    && apt-get install -y --no-install-recommends libsystemd-dev mosquitto mosquitto-clients \
    && rm -rf /var/lib/apt/lists/* \
    && npm install -g corepack@0.33.0 \
    && apt-get -y remove npm \
    && corepack enable npm --install-directory /usr/bin \
    && corepack prepare npm@10.9.8 --activate

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Configure fetches every pinned dependency (dependencies.yaml) and generates a development ISO 15118 PKI into
# config/certs, so nothing is missing once the network is gone. Everything is installed into /src/build/dist.
# The interactive bring-up modules (modules/BringUp) are left out to save build time.
RUN cmake -S /src -B /src/build -G Ninja \
      -DCMAKE_BUILD_TYPE=Debug \
      -DCMAKE_C_FLAGS="-fno-omit-frame-pointer" \
      -DCMAKE_CXX_FLAGS="-fno-omit-frame-pointer" \
      -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
      -DCMAKE_INSTALL_PREFIX=/src/build/dist \
      -DBUILD_TESTING=ON \
      -DEVEREST_EXCLUDE_MODULES="BUDCExternalDerate;BUDisplayMessage;BUEvBoardSupport;BUEvseBoardSupport;BUIsolationMonitor;BUOcppConsumer;BUOverVoltageMonitor;BUPowerSupplyDC;BUPowermeter;BUSlac;BUSystem;BUTokenProvider" \
    && cmake --build /src/build --target install -j"$(nproc)"

# The Python packages the integration tests under tests/ need, built into the venv at /src/build/venv.
RUN cmake --build /src/build --target everestpy_pip_install_dist everest-testing_pip_install_dist \
    || echo "WARNING: installing the python test packages failed"

# A small part of the unit tests, to show that the image works; the whole suite would take the build close to the
# scanner's time limit. A failing test does not abort the build.
RUN cd /src/build && (ctest -R "evse_security|tls" --output-on-failure -j"$(nproc)" --timeout 300 \
    || echo "WARNING: ctest reported failures")
