pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the project'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging the project'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the project'
            }
        }
    }

    post {
        success {
            echo 'Jenkinsfile Pipeline completed successfully!'
        }
        failure {
            echo 'Jenkinsfile Pipeline failed!'
        }
    }
}