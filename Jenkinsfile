pipeline {
agent any

environment {
    REGISTRY = "localhost:5002"
    IMAGE_NAME = "abh-app"
    DOCKER = "C:\\Users\\Yukthishanthi\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
}

stages {

    stage('1. Checkout Code') {
        steps {
            checkout scm
        }
    }

    stage('2. Application Build & Test') {
        steps {
            bat '"C:\\Users\\Yukthishanthi\\AppData\\Local\\Programs\\Python\\Python315\\python.exe" app.py'
        }
    }

    stage('3. Build & Tag Docker Image') {
        steps {
            bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
        }
    }

    stage('4. Push Image to Registry') {
        steps {
            bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
            bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:latest'
        }
    }
}

post {
    success {
        echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available in the registry."
    }
}

}
