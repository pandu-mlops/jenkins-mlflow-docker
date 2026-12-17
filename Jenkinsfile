
pipeline {
    agent any

    stages {

        stage('Docker Version') {
            steps {
                bat 'docker --version'
            }
        }

        stage('Configure Docker') {
            steps {
                bat '''
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"
                    set "PATH=C:\\Users\\abcde\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;%PATH%"
                    docker context ls
                '''
            }
        }

        stage('Check Docker Connection') {
            steps {
                bat '''
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"
                    set "PATH=C:\\Users\\abcde\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;%PATH%"
                    docker --context desktop-linux ps
                '''
            }
        }
    }
}
