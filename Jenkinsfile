
pipeline {
    agent any

    environment {
        DOCKER_PATH = 'C:\\Users\\abcde\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin'
        DOCKER_CONFIG = 'C:\\Users\\abcde\\.docker'
    }

    stages {

        stage('Docker Version') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    docker.exe --version
                '''
            }
        }

        stage('Configure Docker') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"
                    docker.exe context ls
                '''
            }
        }

        stage('Check Docker Connection') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"
                    docker.exe --context desktop-linux ps
                '''
            }
        }
    }
}
