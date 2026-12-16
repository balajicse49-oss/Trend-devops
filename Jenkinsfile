pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'balajimari/trendstore'
        AWS_REGION = 'ap-south-1'
        EKS_CLUSTER = 'brain-tasks-eks'
        K8S_DEPLOYMENT = 'trendstore'
        K8S_CONTAINER = 'trendstore'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh '''
                        docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .
                        docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest
                    '''
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to EKS') {
            steps {
                sh '''
                    export KUBECONFIG=/var/lib/jenkins/.kube/config

                    aws eks update-kubeconfig \
                        --region ${AWS_REGION} \
                        --name ${EKS_CLUSTER}

                    kubectl set image deployment/${K8S_DEPLOYMENT} \
                        ${K8S_CONTAINER}=${DOCKER_IMAGE}:${BUILD_NUMBER}

                    kubectl rollout status deployment/${K8S_DEPLOYMENT} \
                        --timeout=300s
                '''
            }
        }
    }

    post {
        success {
            echo 'TrendStore successfully built, pushed and deployed!'
        }
        failure {
            echo 'Pipeline failed. Please check the Jenkins console output.'
        }
    }
}
