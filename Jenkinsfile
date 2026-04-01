pipeline {
    agent any

    environment {
        IMAGE_NAME = "myweb:latest"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh "eval \$(minikube docker-env) && docker build -t \$IMAGE_NAME ."
            }
        }

        stage('Deploy to Minikube') {
            steps {
                sh "kubectl apply -f myweb-deployment.yaml"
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
