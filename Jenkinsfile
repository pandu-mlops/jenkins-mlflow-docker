
pipeline {
    agent any

    environment {
        DOCKER_PATH = 'C:\\Users\\abcde\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin'
        DOCKER_CONFIG = 'C:\\Users\\abcde\\.docker'
        IMAGE_NAME = 'heartdisease-model'
    }

    stages {

        stage('Docker Check') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"
                    docker.exe --context desktop-linux ps
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"
                    docker.exe --context desktop-linux build -t heartdisease-model .
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"
                    docker.exe --context desktop-linux images
                '''
            }
        }
    }
}
