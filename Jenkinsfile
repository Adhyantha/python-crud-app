pipeline{
    agent any
    environment{
        IMAGE_NAME = "pythoncrudapp"
        IMAGE_TAG = "v1"
    }
    stages{
        stage('Clone Source'){
            steps{
                git branch: 'main',
                url: 'https://github.com/Adhyantha/python-crud-app.git'
            }
        }
        stage('Build Docker Image'){
            steps{
                dir('app'){
                    bat 'docker build -t pythoncrudapp:v1 .'
                }
            }
        }
        stage('Verify Docker Image'){
            steps{
                bat 'docker images'
            }
        }
        stage('Deploy MySQL'){
            steps{
                dir('kubernetes'){
                    bat 'kubectl apply -f mysql-deployment.yaml'
                    bat 'kubectl apply -f mysql-service.yaml'
                }
            }
        }
        stage('Deploy Python App'){
            steps{
                dir('kubernetes'){
                    bat 'kubectl apply -f app-deployment.yaml'
                    bat 'kubectl apply -f app-service.yaml'
                }
            }
        }
        stage('Check Kubernetes Resources'){
            steps{
                bat 'kubectl get pods'
                bat 'kubectl get svc'
                bat 'kubectl get deployments'
            }
        }
        stage('Deploy Helm Chart'){
            steps{
                bat 'helm update --install python-app ./python-crud-chart'
            }
        }
    }
}