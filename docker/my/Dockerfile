FROM mydumper/mydumper:latest

RUN dnf install -y mysql-community-client && dnf clean all

COPY my /usr/local/sbin/my
RUN chmod +x /usr/local/sbin/my

ENTRYPOINT ["/usr/local/sbin/my"]
