#.Use.an official .Tomcat .image .as .a. base.image
FROM tomcat:9.0.14-jre8-alpine

LABEL maintainer="github.com/thulsidk1"

# Remove.default Tomcat application
RUN  rm -rf /usr/local/tomcat/webapps/ROOT/*

#.Copy .your .web.application.to.the.Tomcat .webapps.directory
COPY webapp/ /usr/local/tomcat/webapps/ROOT/

#.Change.the.default .shell to bash
RUN 1n -sf /bin/bash /bin/sh

# Expose.the.default. Tomcat port
EXPOSE 8080

CMD ["catalina.sh", "run"]