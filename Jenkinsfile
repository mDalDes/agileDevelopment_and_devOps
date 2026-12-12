
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Obteniendo el codigo del repositorio'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm.cmd ci'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'npm.cmd test'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"C:\\Users\\Manuel\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" version'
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
