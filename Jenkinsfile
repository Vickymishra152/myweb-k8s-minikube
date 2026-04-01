pipeline {
    agent any

    environment {
        IMAGE_NAME = "myweb:latest"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/<username>/myweb-k8s.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "eval \$(minikube docker-env)"
                    sh "docker build -t \$IMAGE_NAME ."
                }
            }
        }

        stage('Deploy to Minikube') {
            steps {
                script {
                    sh "kubectl apply -f myweb-deployment.yaml"
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh "kubectl get pods"
                sh "kubectl get svc"
            }
        }
    }

    post {
        success {
            echo "Deployment successful!"
        }
        failure {
            echo "Deployment failed!"
        }
    }
}
