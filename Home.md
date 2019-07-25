Welcome to the SampleSonarQubeProject wiki!
# Prerequisites
*  Git Client
*  JDK 1.8
*  Gradle 5.5.1
*  docker 

##### References:
1. ###### Gradle Installation Procedure: https://github.com/rajendrapenumalli/SonarQubeNotes/wiki/Gradle_Intsallation_procedure
2. ######  Git Client Installation Procedure: https://git-scm.com/download/linux
3. ######  Docker Intsallation Procedure: https://phoenixnap.com/kb/how-to-install-docker-on-ubuntu-18-04
***


# SamppleSonarQubeProject

*  Start SonarQube Instance on remote|local|container

* To Pull and Run Sonarqube Docker Container:  **docker run -d --name sonarqube -p 9000:9000  sonarqube:6.7.6-community**

*  Clone SampleSonarQubeProject locally using :     **git clone https://github.com/rajendrapenumalli/SampleSonarQubeProject.git**

*  cd SampleSonarQubeProject directory

*  To list all branches run cmd : **git branch -a**

*  To switch to branch 1.0 : **git checkout 1.0**
   
    * **_gradle clean build check test sonarqube -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=SampleProject_1.0  -Dsonar.scm.provider=git --info_**

*  To switch to branch 2.0 : **git checkout 2.0**
   
    * **_gradle clean build check test sonarqube -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=SampleProject_2.0  -Dsonar.scm.provider=git --info_**

*  To switch to branch 3.0 : **git checkout 3.0**
   
    * **_gradle clean build check test sonarqube -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=SampleProject_3.0  -Dsonar.scm.provider=git --info_**

*  To switch to branch 4.0 : **git checkout 4.0**
   
    * **_gradle clean build check test sonarqube -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=SampleProject_4.0  -Dsonar.scm.provider=git --info_**