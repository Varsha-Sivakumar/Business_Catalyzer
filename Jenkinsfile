pipeline {

    agent any

    environment {
        APP_NAME = 'business-catalyzer'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'

                checkout scm
            }
        }

        stage('Check Tools') {
            steps {
                echo 'Checking Docker and Docker Compose'

                sh '''
                    docker --version
                    docker compose version
                '''
            }
        }

        stage('Validate Docker Compose') {
            steps {
                echo 'Validating docker-compose.yml'

                sh '''
                    docker compose config --quiet
                '''
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building Frontend and Backend Docker Images'

                sh '''
                    docker compose build
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                echo 'Deploying Business Catalyzer'

                sh '''
                    docker compose up -d
                '''
            }
        }

        stage('Check Containers') {
            steps {
                echo 'Checking running containers'

                sh '''
                    docker compose ps
                '''
            }
        }
    }

    post {

        success {
            echo 'Business Catalyzer deployed successfully!'
        }

        failure {
            echo 'Jenkins Pipeline Failed!'
        }

        always {
            echo 'Jenkins Pipeline Execution Completed'
        }
    }
}
