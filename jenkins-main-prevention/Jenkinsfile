pipeline {
  agent any

  options {
    skipDefaultCheckout()
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build') {
      steps {
        bat 'mvn clean package'
      }
    }

    stage('Docker Build') {
      steps {
        bat 'docker build -t hello-gaurav:${BUILD_NUMBER} .'
      }
    }

    stage('Run Container (MAIN ONLY)') {
      when {
        branch 'main'
      }
      steps {
        bat '''
          docker rm -f hello-gaurav || true
          docker run -d --name hello-gaurav hello-gaurav:${BUILD_NUMBER}
        '''
      }
    }
  }
}
