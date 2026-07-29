pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running application tests'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -f docker/Dockerfile -t devops-app:1.0 .'
            }
        }

    }

}
