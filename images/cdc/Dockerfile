FROM quay.io/strimzi/kafka:0.43.0-kafka-3.7.0

USER root
COPY plugins/ /opt/kafka/plugins/

RUN chown -R 1001:0 /opt/kafka/plugins && \
    chmod -R g+rwX /opt/kafka/plugins

USER 1001
