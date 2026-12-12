
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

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

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQubeLocal') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=api-notas \
                            -Dsonar.projectName='API de notas' \
                            -Dsonar.sources=src \
                            -Dsonar.tests=tests \
                            -Dsonar.test.inclusions=**/*.test.js \
                            -Dsonar.exclusions=**/node_modules/**
                        """
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Construyendo la imagen Docker'
                sh 'docker build -t mbadaldesortes/api-notas:1.0 .'
            }
        }

       stage('Security Analysis') {
            steps {
                echo 'Analizando vulnerabilidades con Trivy'

                sh '''
                    trivy image \
                        --image-src docker \
                        --scanners vuln \
                        --severity HIGH,CRITICAL \
                        --exit-code 0 \
                        --no-progress \
                        mbadaldesortes/api-notas:1.0
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Publicando la imagen en Docker Hub'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        set -eu

                        export DOCKER_CONFIG=$(mktemp -d)

                        trap 'docker logout >/dev/null 2>&1 || true; rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKERHUB_TOKEN" | docker login \
                            --username "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        docker push mbadaldesortes/api-notas:1.0
                    '''
                }
            }
        }
    }
}
