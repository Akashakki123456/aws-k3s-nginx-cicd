pipeline {
    agent any

    environment {
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {
        stage('Welcome') {
            steps {
                echo 'Welcome to my AWS DevOps CI/CD Project!'
            }
        }

        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub.'
                sh 'ls -l'
            }
        }

        stage('Update ConfigMap') {
            steps {
                echo 'Updating Nginx website in Kubernetes...'

                sh '''
                    kubectl create configmap nginx-html \
                      --from-file=index.html=index.html \
                      --dry-run=client -o yaml | kubectl apply -f -
                '''
            }
        }

        stage('Restart Nginx') {
            steps {
                sh 'kubectl rollout restart deployment/nginx'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'kubectl rollout status deployment/nginx --timeout=120s'
                sh 'kubectl get pods -l app=nginx'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Nginx website deployed successfully!'
        }

        failure {
            echo 'FAILED: Please check the Jenkins console output.'
        }
    }
}
