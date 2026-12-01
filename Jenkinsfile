pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/YOUR_USERNAME/groovy-docker-automation.git'
            }
        }

        stage('Check Docker') {
            steps {
                bat 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t groovy-nginx-app:latest .'
            }
        }

        stage('Verify Image') {
            steps {
                bat 'docker images groovy-nginx-app'
            }
        }
    }
}
