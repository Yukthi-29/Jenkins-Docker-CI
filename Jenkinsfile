
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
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

        stage('3. Install Dependencies') {
            steps {
                bat '"%PYTHON%" -m pip install --upgrade pip'
                bat '"%PYTHON%" -m pip install -r requirements.txt'
            }
        }

        stage('4. Run Python Application') {
            steps {
                bat '"%PYTHON%" -m py_compile app.py'
            }
        }

        stage('5. Build Docker Image') {
            steps {
                bat 'docker build -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

        stage('6. Push Image to Local Registry') {
            steps {
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }

        stage('7. Verify Docker Image') {
            steps {
                bat 'docker images'
                bat 'curl http://localhost:5000/v2/_catalog'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
