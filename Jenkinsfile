
pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'ap-south-1'
        CLUSTER_NAME = 'EKS-1'
    }

    stages {
        stage('Configure EKS Access') {
            steps {
                sh '''
                    aws eks update-kubeconfig \
                      --name "$CLUSTER_NAME" \
                      --region "$AWS_DEFAULT_REGION"

                    echo "Checking Kubernetes context"
                    kubectl config current-context

                    echo "Checking EKS worker nodes"
                    kubectl get nodes

                    echo "Checking deployment permissions"
                    kubectl auth can-i create deployments -n webapps

                    echo "Checking service permissions"
                    kubectl auth can-i create services -n webapps
                '''
            }
        }
    }
}
