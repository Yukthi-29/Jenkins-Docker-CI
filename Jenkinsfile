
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
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" --version'
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
            }
        }

        stage('3. Verify Docker') {
            steps {
                withEnv(["PATH+DOCKER=C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin"]) {
                    bat 'where docker'
                    bat 'docker --version'
                    bat 'docker info'
                }
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                withEnv(["PATH+DOCKER=C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin"]) {
                    bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
                }
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                withEnv(["PATH+DOCKER=C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin"]) {
                    bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                    bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
                }
            }
        }
    }

    post {

        success {
            echo "Pipeline succeeded!"
            echo "Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }

        failure {
            echo "Pipeline failed! Please check the Console Output for errors."
        }

        always {
            echo "Jenkins Pipeline execution completed."
        }
    }
}

