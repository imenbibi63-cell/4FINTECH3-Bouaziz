pipeline {
  agent any
  environment {
    IMAGE = 'imenbouaziz/imenbouaziz-4fintech3-gestionprojets'
  }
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
    stage('Docker Build') {
      steps {
        sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest backend'
        sh 'docker build -t $IMAGE-front:$BUILD_NUMBER -t $IMAGE-front:latest frontend'
      }
    }
    stage('Docker Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo $DH_PASS | docker login -u $DH_USER --password-stdin'
          sh 'docker push $IMAGE:$BUILD_NUMBER'
          sh 'docker push $IMAGE:latest'
          sh 'docker push $IMAGE-front:$BUILD_NUMBER'
          sh 'docker push $IMAGE-front:latest'
        }
      }
    }
    stage('Deploy Kubernetes') {
      steps {
        sh 'kubectl apply -f k8s/mysql.yaml'
        sh 'sed "s|$IMAGE:latest|$IMAGE:$BUILD_NUMBER|" k8s/backend.yaml | kubectl apply -f -'
        sh 'sed "s|$IMAGE-front:1.0|$IMAGE-front:$BUILD_NUMBER|" k8s/frontend.yaml | kubectl apply -f -'
        sh 'kubectl rollout status deployment/backend --timeout=900s'
        sh 'kubectl rollout status deployment/frontend --timeout=900s'
      }
    }
  }
  post {
    success { archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true }
  }
}
