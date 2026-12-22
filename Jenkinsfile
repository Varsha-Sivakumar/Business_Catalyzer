pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'sanjini09'
        EC2_USER = 'ubuntu'
        EC2_HOST = '13.60.52.161'
        IMAGE_TAG = 'latest'
        PROJECT_DIR = '/home/ubuntu/Business_Catalyzer'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading project from GitHub'
                git branch: 'main',
                    url: 'https://github.com/Varsha-Sivakumar/Business_Catalyzer.git'
            }
        }

        stage('Build Docker Images') {
            steps {
                echo 'Building frontend and backend images'
                sh '''
                    docker compose build backend frontend
                '''
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_PASS'
                )]) {
                    sh '''
                        set -e
                        echo "$DH_PASS" | docker login \
                            -u "$DH_USER" \
                            --password-stdin

                        docker compose push backend frontend
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                sshagent(credentials: ['ec2-ssh-key']) {
                    sh '''
                        set -e
                        ssh -o StrictHostKeyChecking=no \
                            ${EC2_USER}@${EC2_HOST} "
                            set -e
                            cd ${PROJECT_DIR}
                            git pull origin main
                            docker compose pull backend frontend
                            docker compose up -d
                            docker image prune -f
                        "
                    '''
                }
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    echo "Checking application..."
                    sleep 15
                    curl -f --retry 5 --retry-delay 5 \
                        http://${EC2_HOST}/
                    echo "Application is running successfully!"
                '''
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f || true'
        }
        success {
            echo 'Business Catalyzer deployed successfully!'
        }
        failure {
            echo 'Deployment failed. Check Jenkins console output.'
        }
    }
}
