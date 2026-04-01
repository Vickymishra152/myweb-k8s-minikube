pipeline {
    agent any

    environment {
        IMAGE_NAME = "myweb:latest"
        DEPLOYMENT_NAME = "myweb-deployment"
        SERVICE_NAME = "myweb-deployment"
    }

    stages {

        stage('Start Minikube') {
            steps {
                sh '''
                # Start Minikube if not already running
                minikube status || minikube start --driver=docker --memory=2500mb
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                # Point Docker CLI to Minikube
                eval $(minikube docker-env)
                docker build -t $IMAGE_NAME .
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                # Apply deployment and service
                kubectl apply -f deployment.yaml
                kubectl apply -f service.yaml
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                # Wait for pods to be ready
                kubectl rollout status deployment/$DEPLOYMENT_NAME
                kubectl get pods
                kubectl get svc
                '''
            }
        }

        stage('Test App') {
            steps {
                sh '''
                # Get Minikube IP and NodePort
                NODE_IP=$(minikube ip)
                NODE_PORT=$(kubectl get svc $SERVICE_NAME -o=jsonpath='{.spec.ports[0].nodePort}')
                echo "App available at http://$NODE_IP:$NODE_PORT"
                
                # Optional: test with curl
                curl -I http://$NODE_IP:$NODE_PORT
                '''
            }
        }
    }

    post {
        always {
            echo "Pipeline finished."
        }
        success {
            echo "Deployment successful!"
        }
        failure {
            echo "Pipeline failed. Check logs!"
        }
    }
}
