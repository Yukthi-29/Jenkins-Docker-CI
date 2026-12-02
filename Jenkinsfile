
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5001"
        IMAGE_NAME = "abh-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat 'py -3.13 --version'
                bat 'py -3.13 app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }
    }

    post {

        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }

        failure {
            echo "Pipeline failed! Please check the Console Output for errors."
        }

        always {
            echo "Jenkins Pipeline execution completed."
        }
    }
}
