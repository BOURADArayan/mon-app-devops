pipeline {
    agent any
    
    environment {
        DOCKER_IMAGE = "mon-app-devops"
        DOCKER_TAG = "${BUILD_NUMBER}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/VOTRE_USERNAME/mon-app-devops.git'
            }
        }
        
        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} ."
                    sh "docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest"
                }
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
                // Ajoutez vos tests ici
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    sh "docker stop mon-app || true"
                    sh "docker rm mon-app || true"
                    sh "docker run -d -p 3001:3000 --name mon-app ${DOCKER_IMAGE}:latest"
                }
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline réussi! 🎉'
        }
        failure {
            echo 'Pipeline échoué! ❌'
        }
    }
}
