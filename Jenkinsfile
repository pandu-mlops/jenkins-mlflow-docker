
pipeline {
    agent any

    environment {
        DOCKER_PATH = 'C:\\Users\\abcde\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin'
        DOCKER_CONFIG = 'C:\\Users\\abcde\\.docker'
        IMAGE_NAME = 'heartdisease-model'
        CONTAINER_NAME = 'model'
    }

    stages {

        stage('Getting Project from Git') {
            steps {
                echo 'Downloading project from GitHub...'

                git branch: 'master',
                    url: 'https://github.com/03sarath/jenkins-mlflow-docker.git'
            }
        }

        stage('Docker Verification') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"

                    docker.exe --context desktop-linux --version
                    docker.exe --context desktop-linux ps
                '''
            }
        }

        stage('Building Docker Image') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"

                    docker.exe --context desktop-linux build -t heartdisease-model .
                '''
            }
        }

        stage('Running Docker Container') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"

                    docker.exe --context desktop-linux rm -f model 2>NUL
                    docker.exe --context desktop-linux run -d --name model heartdisease-model
                '''
            }
        }

        stage('Preprocessing Stage') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"

                    docker.exe --context desktop-linux exec model python preprocessing.py
                '''
            }
        }

        stage('Training Stage') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"

                    docker.exe --context desktop-linux exec model python train.py
                '''
            }
        }

        stage('Manual Approval for Model Registration') {
            steps {
                script {
                    input message: 'Model training completed. Please register your ML model and approve to proceed to testing.',
                          ok: 'Approve Model Registration'
                }
            }
        }

        stage('Test Stage') {
            steps {
                bat '''
                    set "PATH=%DOCKER_PATH%;%PATH%"
                    set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"

                    docker.exe --context desktop-linux exec model python test.py
                '''
            }
        }
    }

    post {
        always {
            bat '''
                set "PATH=%DOCKER_PATH%;%PATH%"
                set "DOCKER_CONFIG=C:\\Users\\abcde\\.docker"

                docker.exe --context desktop-linux rm -f model 2>NUL
            '''
        }

        success {
            echo 'Heart Disease ML pipeline completed successfully!'
        }

        failure {
            echo 'Heart Disease ML pipeline failed. Check Console Output.'
        }
    }
}
