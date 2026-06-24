# SC-001 (VC-53637): upgraded from EOL alpine:3.5 to alpine:3.20
# SC-002 (VC-53610): upgraded from Apache Ant 1.9.8 (CVE-2020-1945, CVE-2021-31685, CVE-2022-24613) to 1.10.15
# SC-013/SC-004 (VC-53637/VC-53610): sonar-ant-task 2.3 retained; informational only (archived) + legal review required (LGPL-3.0)
FROM alpine:3.20

#Create Ant Dir
RUN mkdir -p /opt/ant/
#Download Ant 1.10.15
RUN wget --https-only --secure-protocol=TLSv1_2 https://archive.apache.org/dist/ant/binaries/apache-ant-1.10.15-bin.tar.gz -P /opt/ant && \
    echo "d78427aff207592c024ff1552dc04f7b57065a195c42d398fcffe7a0145e8d00cd46786f5aa52e77ab0fdf81334f065eb8011eecd2b48f7228e97ff4cb20d16c  /opt/ant/apache-ant-1.10.15-bin.tar.gz" | sha512sum -c -
#Unpack Ant
RUN tar -xvzf /opt/ant/apache-ant-1.10.15-bin.tar.gz -C /opt/ant/
# Remove tar file
RUN rm -f /opt/ant/apache-ant-1.10.15-bin.tar.gz
#Drop Sonarqube lib
# TODO (VC-53637/VC-53610): sonar-ant-task 2.3 is archived (no further security patches) and LGPL-3.0 (legal review required).
# Replace with a supported SonarQube integration when available. Retained here to preserve existing functionality.
RUN wget --https-only --secure-protocol=TLSv1_2 https://downloads.sonarsource.com/plugins/org/codehaus/sonar-plugins/sonar-ant-task/2.3/sonar-ant-task-2.3.jar -P /opt/ant/apache-ant-1.10.15/lib/ && \
    echo "c96fd09dfd0ff9907d3467de5fe17b3fb9f3c95a74afaa4021d80b5da436f61e  /opt/ant/apache-ant-1.10.15/lib/sonar-ant-task-2.3.jar" | sha256sum -c -
#Install JDK 17
RUN apk --update add openjdk17
#Install GIT
RUN apk --update add git
#Install Curl
RUN apk --update add curl
#Setting Ant Home
ENV ANT_HOME=/opt/ant/apache-ant-1.10.15
#Setting Ant Params
ENV ANT_OPTS="-Xms256M -Xmx512M"
#Updating Path
ENV PATH="${PATH}:${HOME}/bin:${ANT_HOME}/bin"
