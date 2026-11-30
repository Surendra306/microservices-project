
pipeline {
    agent any

    stages {

        // STEP 1: CHECK EKS CONNECTION
        stage('Check EKS Connection') {
            steps {
                withKubeCredentials(kubectlCredentials: [[
                    caCertificate: '',
                    clusterName: 'EKS-1',
                    contextName: '',
                    credentialsId: 'k8-token',
                    namespace: 'webapps',
                    serverUrl: 'https://594AEAD6D157A1080693230A38CDDBD1.gr7.ap-south-1.eks.amazonaws.com'
                ]]) {
                    sh '''
                        echo "========== Kubernetes Context =========="
                        kubectl config current-context

                        echo "========== Kubernetes Nodes =========="
                        kubectl get nodes

                        echo "========== Deployment Permission =========="
                        kubectl auth can-i create deployments -n webapps

                        echo "========== Namespace =========="
                        kubectl get namespace webapps
                    '''
                }
            }
        }

        // STEP 2: DEPLOY APPLICATION
        stage('Deploy To Kubernetes') {
            steps {
                withKubeCredentials(kubectlCredentials: [[
                    caCertificate: '',
                    clusterName: 'EKS-1',
                    contextName: '',
                    credentialsId: 'k8-token',
                    namespace: 'webapps',
                    serverUrl: 'https://594AEAD6D157A1080693230A38CDDBD1.gr7.ap-south-1.eks.amazonaws.com'
                ]]) {
                    sh '''
                        kubectl apply -f deployment-service.yml -n webapps
                    '''
                }
            }
        }

        // STEP 3: VERIFY DEPLOYMENT
        stage('Verify Deployment') {
            steps {
                withKubeCredentials(kubectlCredentials: [[
                    caCertificate: '',
                    clusterName: 'EKS-1',
                    contextName: '',
                    credentialsId: 'k8-token',
                    namespace: 'webapps',
                    serverUrl: 'https://594AEAD6D157A1080693230A38CDDBD1.gr7.ap-south-1.eks.amazonaws.com'
                ]]) {
                    sh '''
                        echo "========== Deployments =========="
                        kubectl get deployments -n webapps

                        echo "========== Pods =========="
                        kubectl get pods -n webapps

                        echo "========== Services =========="
                        kubectl get svc -n webapps
                    '''
                }
            }
        }
    }
}
