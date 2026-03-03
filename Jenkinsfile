pipeline {
    agent any

    stages {

        stage('Check Kubernetes') {
            steps {
                sh 'kubectl get nodes'
            }
        }

        stage('Deploy with Helm') {
            steps {
                sh '''
                helm upgrade --install demo microservices/microservices-deploy \
                --namespace demo --create-namespace
                '''
            }
        }
    }
}
