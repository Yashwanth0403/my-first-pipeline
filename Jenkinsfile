
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh 'test -f index.html'
                echo 'Website file exists!'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-first-pipeline:latest .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f my-first-pipeline || true'
                sh 'docker run -d --restart unless-stopped -p 80:80 --name my-first-pipeline my-first-pipeline:latest'
            }
        }
    }
}
