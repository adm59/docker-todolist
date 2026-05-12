pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t todolistjenkins .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d -p 3001:3000 --name todocontainer todolistjenkins'
            }
        }

        stage('Cleanup Containers') {
            steps {
                bat 'docker container prune -f'
            }
        }

        stage('Cleanup Images') {
            steps {
                bat 'docker image prune -f'
            }
        }

    }
}