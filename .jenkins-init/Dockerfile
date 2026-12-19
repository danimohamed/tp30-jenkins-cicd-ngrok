FROM jenkins/jenkins:lts-jdk21

USER root
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugins -f /usr/share/jenkins/ref/plugins.txt \
    && chown -R jenkins:jenkins /usr/share/jenkins/ref \
    && chmod -R u+w,go-w /usr/share/jenkins/ref
USER jenkins
