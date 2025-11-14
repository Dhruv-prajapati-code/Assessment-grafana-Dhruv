FROM fluent/fluentd:v1.16-debian-1.0

USER root
RUN gem install fluent-plugin-grafana-loki

COPY fluent.conf /fluentd/etc/fluent.conf

USER fluent
