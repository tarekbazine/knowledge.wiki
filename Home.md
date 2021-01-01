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
http://localhost:9000/api/issues/search?componentKeys=coliv-backend&resolved=false -Dsonar.analysis.mode=preview -Dsonar.report.export.path=sonar-report.json


- flutter

*bundl is better : flutter build appbundle

flutter clean

flutter build apk --release

flutter run --release

flutter install 

flutter build appbundle --target-platform android-arm,android-arm64,android-x64
	
java -jar bundletool-all-0.14.0.jar build-apks --bundle=app_v0.12.aab --output=app_v0.12.apk

- hash key : signing apk

keytool -exportcert -alias key -keystore key.jks | "C:\Program Files\Git\usr\bin\openssl.exe" sha1 -binary | "C:\Program Files\Git\usr\bin\openssl.exe" base64

echo -n "[YYYY]" | openssl dgst -binary -sha1 | openssl enc -base64

echo -n "[XXXXXX]" | openssl dgst -binary -sha1 | openssl enc -base64

echo -n [XXXXXX] | openssl dgst -binary -sha1 | openssl enc -base64


- php / laravel / vagrant

composer dump-autoload -o

php -S localhost:8080 -t public -ddisplay_errors=1 -dzned_extension=xdebug.so

vagrant ssh -- -v

- git

https://try.github.io

git checkout [newbranch]

- Architecture
  - micro frontend 
https://medium.com/@lucamezzalira/i-dont-understand-micro-frontends-88f7304799a9
