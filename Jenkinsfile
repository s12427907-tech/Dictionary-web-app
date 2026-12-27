pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'docker build -t dictionary-web-app .'
      }
    }
    stage('Deploy') {
      steps {
        sh 'docker rm -f dictionary-web-app || true'
        sh 'docker run -d --name dictionary-web-app -p 8082:80 dictionary-web-app'
      }
    }
  }
}
