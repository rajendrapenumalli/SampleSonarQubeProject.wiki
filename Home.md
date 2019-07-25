Welcome to the SampleSonarQubeProject wiki!
# Prerequisites
*  Git Client
*  JDK 1.8
*  Gradle
*  docker 

##### References:
1. ###### Gradle Installation Procedure: https://github.com/rajendrapenumalli/SonarQubeNotes/wiki/Gradle_Intsallation_procedure
2. ######  Git Client Installation Procedure: https://git-scm.com/download/linux
3. ######  Docker Intsallation Procedure: https://phoenixnap.com/kb/how-to-install-docker-on-ubuntu-18-04
***


# SamppleSonarQubeProject

*  Start SonarQube Instance on remote|local|Container
*  docker run -d --name sonarqube -p 9000:9000  sonarqube:6.7.6-community

*  Clone Project Locally using:     git clone https://github.com/rajendrapenumalli/SampleSonarQubeProject.git

*  cd SampleSonarQubeProject directory



#### If Sonarqube Server Running Locally  

* Run Gradle Command:        gradle clean build check test jacocoTestReport sonarqube --info

#### If Sonarqube Server Running On remore (example: http://192.168.20.111:9000 )

* Run Gradle Command  :
gradle clean build check test sonarqube -Dsonar.host.url=http://192.168.20.111:9000 -Dsonar.projectKey=SampleProject_<branch> --info
      
Samples:
* gradle clean build check test sonarqube -Dsonar.host.url=http://192.168.20.111:9000 -Dsonar.projectKey=SampleProject_1.0 --info

* gradle clean build check test sonarqube -Dsonar.host.url=http://192.168.20.111:9000 -Dsonar.projectKey=SampleProject_2.0 --info

* gradle clean build check test sonarqube -Dsonar.host.url=http://192.168.20.111:9000 -Dsonar.projectKey=SampleProject_3.0 --info

* gradle clean build check test sonarqube -Dsonar.host.url=http://192.168.20.111:9000 -Dsonar.projectKey=SampleProject_4.0 --info

* Run Gradle Command:        gradle clean build check test sonarqube -Dsonar.host.url=http://localhost:9000 --info
