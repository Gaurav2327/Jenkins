pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['sandbox', 'qa'],
            description: 'Select the environment to deploy'
        )
        booleanParam(
            name: 'DRY_RUN',
            defaultValue: true,
            description: 'If true, only build Docker image, do not run container'
        )
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build JAR') {
            steps {
                echo "Building Java project..."
                bat 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                echo "Building Docker image for environment: ${params.ENVIRONMENT}"
                bat """
                docker build -t gdimg-${params.ENVIRONMENT}:latest .
                """
            }
        }

        stage('Run Container') {
            when {
                expression { return !params.DRY_RUN } // Only run if not dry run
            }
            steps {
                echo "Running container in environment: ${params.ENVIRONMENT}"
                bat """
                docker stop gdcon-${params.ENVIRONMENT} || echo Container not running
                docker rm gdcon-${params.ENVIRONMENT} || echo Container does not exist
                docker run  --name gdcon-${params.ENVIRONMENT} gdimg-${params.ENVIRONMENT}:latest
                """
            }
        }
    }

    post {
        always {
            echo 'Cleaning up workspace, containers, and dangling images...'

            bat """
            REM Stop & remove environment containers safely
            docker stop gdcon-sandbox || echo Sandbox container not running
            docker rm gdcon-sandbox || echo Sandbox container does not exist
            docker stop gdcon-qa || echo QA container not running
            docker rm gdcon-qa || echo QA container does not exist

            REM Remove dangling images safely
            docker system prune -f || echo No dangling images to remove
            """

            echo 'Cleaning Jenkins workspace...'
            deleteDir()
        }
    }
}