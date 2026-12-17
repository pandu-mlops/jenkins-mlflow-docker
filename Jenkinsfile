
pipeline {
    agent any

    environment {
        DOCKER_PATH = 'C:\\Users\\abcde\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin'
        DOCKER_CONFIG = 'C:\\Users\\abcde\\.docker'
    }

    stages {

        stage('Check Docker Version') {
            steps {
                bat 'set PATH=%DOCKER_PATH%;%PATH% && docker --version'
            }
        }

        stage('Check Docker Context') {
            steps {
                bat 'set DOCKER_CONFIG=%DOCKER_CONFIG% && set PATH=%DOCKER_PATH%;%PATH% && docker context ls'
            }
        }

        stage('Check Docker Containers') {
            steps {
                bat 'set DOCKER_CONFIG=%DOCKER_CONFIG% && set PATH=%DOCKER_PATH%;%PATH% && docker --context desktop-linux ps'
            }
        }
    }
}

