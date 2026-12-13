FROM postgres:15-bookworm
RUN apt-get update && apt-get install -y --no-install-recommends python3-venv curl \
    && rm -rf /var/lib/apt/lists/* \
    && python3 -m venv /opt/patroni \
    && /opt/patroni/bin/pip install --no-cache-dir 'patroni[zookeeper]==4.1.0' psycopg2-binary
ENV PATH="/opt/patroni/bin:$PATH"
COPY postgres0.yml postgres1.yml /
USER postgres
ENTRYPOINT ["patroni"]
