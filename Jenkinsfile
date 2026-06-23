pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')
        IMAGE_NAME = 'timotheh/api-node'
        AWS_VM_IP = '51.20.82.121'
    }

    stages {
        stage('Récupération du code') {
            steps {
                git branch: 'main', url: 'https://github.com/Fvrenn/api-node.git'
            }
        }

        stage('Build image Docker') {
            steps {
                sh 'docker build -t $IMAGE_NAME:latest .'
            }
        }

        stage('Push DockerHub') {
            steps {
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh 'docker push $IMAGE_NAME:latest'
            }
        }

        stage('Déploiement AWS') {
            steps {
                sh '''
                    ssh -o StrictHostKeyChecking=no -i /root/.ssh/jenkins-aws ubuntu@51.20.82.121 "
                        docker pull timotheh/api-node:latest &&
                        docker stop api-node || true &&
                        docker rm api-node || true &&
                        docker run -d --name api-node -p 3000:3000 timotheh/api-node:latest
                    "
                '''
            }
        }
    }

    post {
        success { echo 'API déployée avec succès !' }
        failure { echo 'Échec du déploiement de l\'API.' }
    }
}
