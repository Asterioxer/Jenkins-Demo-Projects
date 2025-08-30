pipeline {
  agent any
  stages {
    stage('Clone') {
      steps {
        echo 'Checking out source code...'
        git url: 'https://github.com/Asterioxer/Jenkins-Demo-Projects.git', branch: 'main'
      }
    }
    stage('Build') {
      steps {
        echo 'Building the project...'
      }
    }
    stage('Test') {
      steps {
        echo 'Running tests...'
      }
    }
    stage('Deploy') {
      steps {
        echo 'Deploying the project...'
      }
    }
  }
  post {
    success {
      echo 'Pipeline completed successfully!'
    }
    failure {
      echo 'Pipeline failed. Please check the logs.'
    }
  }
}
