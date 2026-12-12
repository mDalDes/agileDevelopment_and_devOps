
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Obteniendo el codigo del repositorio'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t mbadaldesortes/api-notas:1.0 .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Publicando la imagen en Docker Hub'
            }
        }

        stage('Security Analysis') {
            steps {
                echo 'Realizando el analisis de seguridad'
            }
        }
    }
}
