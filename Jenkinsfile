pipeline {
    agent any

    environment {
        IMAGE_NAME = "myweb:latest"
    }

    triggers {
        pollSCM('H/5 * * * *')   // check GitHub every 5 minutes
    }

    stages {

        stage('Build Image in Minikube') {
            steps {
                sh '''
                echo "Building Docker image inside Minikube..."
                minikube image build -t myweb:latest .
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                echo "Deploying to Kubernetes..."
                kubectl apply -f myweb-deployment.yaml
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                echo "Checking pods..."
                kubectl get pods

                echo "Checking services..."
                kubectl get svc
                '''
            }
        }

        stage('Test Website') {
            steps {
                sh '''
                echo "Getting service URL..."
                URL=$(minikube service myweb-deployment --url)
                echo "Service URL: $URL"

                echo "Testing with curl..."
                curl -I $URL || true
                '''
            }
        }
    }

    post {
        success {
            echo "✅ CI/CD Pipeline executed successfully!"
        }
        failure {
            echo "❌ Pipeline failed. Check logs!"
        }
    }
}
