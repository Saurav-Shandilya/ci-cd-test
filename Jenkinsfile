pipeline {
    agent any

    environment {
        APP_NAME = 'Demo Application'
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building ${APP_NAME}"
                sh 'mkdir -p build'
                sh 'cp index.html build/'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                sh 'test -f build/index.html'
                sh 'grep "Hello CI/CD" build/index.html'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
                sh 'mkdir -p deployment'
                sh 'cp build/index.html deployment/'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Successful'
        }

        failure {
            echo 'CI/CD Pipeline Failed'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
