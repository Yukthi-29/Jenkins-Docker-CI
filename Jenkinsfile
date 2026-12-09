
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5002"
        IMAGE_NAME = "abh-app"
        PYTHON = "C:\\Users\\Yukthishanthi\\AppData\\Local\\Programs\\Python\\Python315\\python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Check Python and Docker') {
            steps {
                bat '"%PYTHON%" --version'
                bat 'docker --version'
            }
        }

        stage('3. Application Build & Test') {
            steps {
                bat '"%PYTHON%" app.py'
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                bat 'docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }

        stage('6. Verify Registry') {
            steps {
                bat 'curl http://localhost:5002/v2/_catalog'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Docker image pushed to localhost:5002"
        }

        failure {
            echo "Pipeline failed. Check Console Output."
        }
    }
}
