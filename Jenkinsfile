pipeline {
    agent any

    environment {
        REGISTRY   = "localhost:5000"
        IMAGE_NAME = "abh-app"
        PYTHON     = "C:\\Users\\HP\\AppData\\Local\\Programs\\Python\\Python314\\python.exe"
        DOCKER     = "C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Install Dependencies') {
            steps {
                bat '"%PYTHON%" --version'
                bat '"%PYTHON%" -m pip install --upgrade pip'
                bat 'if exist requirements.txt "%PYTHON%" -m pip install -r requirements.txt'
            }
        }

        stage('3. Build Docker Image') {
            steps {
                bat '"%DOCKER%" build -t %IMAGE_NAME%:%BUILD_NUMBER% -t %IMAGE_NAME%:latest .'
            }
        }

        stage('4. Tag & Push to Registry') {
            steps {
                bat '"%DOCKER%" tag %IMAGE_NAME%:latest %REGISTRY%/%IMAGE_NAME%:latest'
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }

        stage('5. Run Container') {
            steps {
                bat '"%DOCKER%" rm -f %IMAGE_NAME% || exit 0'
                bat '"%DOCKER%" run -d --name %IMAGE_NAME% -p 5000:5000 %IMAGE_NAME%:latest'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
        }
        failure {
            echo "Pipeline failed. Check Jenkins console output."
        }
    }
}
