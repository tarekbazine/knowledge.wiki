Welcome to the Tarek BAZINE wikis!


the idea is to build my personal wiki

something similar to https://github.com/kylecoberly/knowledge/wiki


***

# draft


- docker

docker logs [container-name] -f

- system
sudo su -

chown -R <owner> <folder_1>

- nginx
sudo systemctl reload nginx

sudo systemctl status nginx

- Testing

mvn -Dtest=UsersServiceImplTest test

mvn spring-boot:run -Dspring.profiles.active=dev


- Sonarqube

jdk prblm : https://stackoverflow.com/questions/27562943/start-sonarqube-server-with-specific-jdk
port prblm : https://stackoverflow.com/questions/47294700/sonarqube-exception-caught-on-transport-layer

1 mvn test 

2 mvn sonar:sonar   -Dsonar.projectKey=[project-name]   -Dsonar.host.url=http://localhost:9023   -Dsonar.login=[hash]


-- export
http://localhost:9000/api/issues/search?componentKeys=coliv-backend&resolved=false

 -Dsonar.analysis.mode=preview -Dsonar.report.export.path=sonar-report.json



