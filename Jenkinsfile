pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading Shopping Application code'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t shopping-app:latest .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh '''
                docker rm -f shopping-app || true
                docker run -d -p 8081:80 --name shopping-app shopping-app:latest
                '''
            }
        }
    }
}
