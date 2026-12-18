pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { git branch: 'main', url: 'https://github.com/imenbibi63-cell/4FINTECH3-Bouaziz.git' }
    }
    stage('Build') {
      steps { dir('backend') { sh 'mvn clean compile' } }
    }
    stage('Tests') {
      steps { dir('backend') { sh 'mvn test' } }
    }
    stage('SonarQube') {
      steps {
        dir('backend') {
          withSonarQubeEnv('sonarqube') {
            sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar -Dsonar.projectKey=gestion-projets -Dsonar.projectName="Gestion Projets - Bouaziz"'
          }
        }
      }
    }
    stage('Package') {
      steps { dir('backend') { sh 'mvn package -DskipTests' } }
    }
  }
  post {
    success { archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true }
  }
}
