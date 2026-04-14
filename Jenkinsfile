pipeline {
  agent any

  environment {
    IMAGE_NAME = "myapp"
  }

  stages {

    stage('Build Blue Image') {
      steps {
        sh 'docker build -t myapp:v1 app/'
      }
    }

    stage('Build Green Image') {
      steps {
        sh 'docker build -t myapp:v2 app/'
      }
    }

    stage('Deploy Blue') {
      steps {
        sh 'kubectl apply -f deployment-blue.yaml'
        sh 'kubectl apply -f service.yaml'
      }
    }

    stage('Deploy Green') {
      steps {
        sh 'kubectl apply -f deployment-green.yaml'
      }
    }

    stage('Switch Traffic') {
      steps {
        input "Switch to Green?"
        sh '''
        kubectl patch service myapp-service \
        -p '{"spec":{"selector":{"app":"myapp","color":"green"}}}'
        '''
      }
    }
  }
}