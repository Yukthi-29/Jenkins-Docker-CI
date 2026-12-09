pipeline {
    agent any

    environment {
        REGISTRY   = "localhost:5000"
        IMAGE_NAME = "abh-app"
        PYTHON     = "C:\\Users\\Yukthishanthi\\AppData\\Local\\Programs\\Python\\Python315\\python.exe"
        DOCKER     = "C:\\Users\\Yukthishanthi\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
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
                bat '"%DOCKER%" --version'
                bat '"%DOCKER%" info'
            }
        }

        stage('3. Application Build & Test') {
            steps {
                bat '"%PYTHON%" -m py_compile app.py'
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }

        stage('6. Verify Registry Image') {
            steps {
                bat '"%DOCKER%" images'
                bat 'curl http://localhost:5000/v2/_catalog'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        }

        failure {
            echo "Pipeline failed. Check the console output."
        }
    }
}
