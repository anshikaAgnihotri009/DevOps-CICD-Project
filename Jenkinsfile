pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/anshikaAgnihotri009/DevOps-CICD-Project'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-project .'
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                docker rm -f devops-website || true
                docker run -d -p 8081:80 --name devops-website devops-project
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                echo 'Website deployment completed!'
            }
        }
    }
}