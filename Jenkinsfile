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
                echo 'Preparando las dependencias de Node.js'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Ejecutando los tests automatizados'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Preparando la imagen Docker'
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