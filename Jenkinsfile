pipeline {
    agent any

    environment {
        // ---- EDIT THESE ----
        DOCKERHUB_USER   = 'sanjini09'
        IMAGE_NAME       = 'business-catalyzer'
        CONTAINER_NAME   = 'business-catalyzer'
        HOST_PORT        = '80'     // port exposed on the EC2 instance
        CONTAINER_PORT   = '3000'   // port your app listens on inside the container
                                    // (Node: 3000, Flask: 5000, Django/FastAPI: 8000, Spring Boot: 8080)
        EC2_USER         = 'ubuntu' // 'ec2-user' for Amazon Linux
        EC2_HOST         = '51.21.192.153'
        // --------------------

        IMAGE_TAG        = "${env.BUILD_NUMBER}"
        FULL_IMAGE       = "${DOCKERHUB_USER}/${IMAGE_NAME}"
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Varsha-Sivakumar/Business_Catalyzer.git'
                    // If the repo is private, add: credentialsId: 'github-creds'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${FULL_IMAGE}:${IMAGE_TAG} -t ${FULL_IMAGE}:latest .
                '''
            }
        }

        // Optional: uncomment and adapt to your stack
        // stage('Test') {
        //     steps {
        //         sh 'docker run --rm ${FULL_IMAGE}:${IMAGE_TAG} npm test'
        //     }
        // }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'sanjini09',
                    passwordVariable: 'dckr_pat__vdFrNbJbvnL13Zwgy4LMGyCjkI')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push ${FULL_IMAGE}:${IMAGE_TAG}
                        docker push ${FULL_IMAGE}:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                sshagent(credentials: ['ec2-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} "
                            set -e
                            docker pull ${FULL_IMAGE}:${IMAGE_TAG}
                            docker stop ${CONTAINER_NAME} || true
                            docker rm ${CONTAINER_NAME} || true
                            docker run -d \
                                --name ${CONTAINER_NAME} \
                                --restart unless-stopped \
                                -p ${HOST_PORT}:${CONTAINER_PORT} \
                                ${FULL_IMAGE}:${IMAGE_TAG}
                            docker image prune -f
                        "
                    '''
                }
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    sleep 10
                    curl -f --retry 5 --retry-delay 5 http://${EC2_HOST}:${HOST_PORT}/ || \
                      (echo "Health check failed" && exit 1)
                '''
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f || true'
        }
        success {
            echo "Deployed ${FULL_IMAGE}:${IMAGE_TAG} to http://${EC2_HOST}:${HOST_PORT}"
        }
        failure {
            echo 'Pipeline failed. Check the stage logs above.'
        }
    }
}
