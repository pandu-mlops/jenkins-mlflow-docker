
pipeline {
    agent any

    environment {
        DOCKER_PATH = 'C:\\Users\\abcde\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin'
        DOCKER_CONFIG = 'C:\\Users\\abcde\\.docker'
    }

    stages {

        stage('Check Docker') {
            steps {
                bat '''
                    set PATH=%DOCKER_PATH%;%PATH%
                    set DOCKER_CONFIG=%DOCKER_CONFIG%

                    docker --context desktop-linux --version
                    docker --context desktop-linux ps
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '''
                    set PATH=%DOCKER_PATH%;%PATH%
                    set DOCKER_CONFIG=%DOCKER_CONFIG%

                    docker --context desktop-linux build -t heartdisease-model .
                    bat 'docker run -d --name model heartdisease-model'
                '''
            }
        }
    }
}

        stage('Preprocessing Stage') {
            steps {
                bat 'docker container exec model python3 preprocessing.py'
            }
        }
        stage('Training Stage') {
            steps {
                bat 'docker container exec model python3 train.py'
            }
        }
        stage('Manual Approval for Model Registration') {
            steps {
                script {
                    input message: "Model training completed. Please register your ML model and approve to proceed to testing."
                }
            }
        }
        stage('Test Stage') {
            steps {
                bat 'docker container exec model python3 test.py'
                bat 'docker rm -f model'
            }
        }
    }
}
