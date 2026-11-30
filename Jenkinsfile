
pipeline {
    agent any

    stages {
        stage('Check Jenkins AWS Access') {
            steps {
                sh '''
                    echo "Checking Jenkins user"
                    whoami

                    echo "Checking AWS CLI"
                    aws --version

                    echo "Checking AWS identity"
                    aws sts get-caller-identity
                '''
            }
        }
    }
}
