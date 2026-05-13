pipeline {
    agent any
    
    environment {
        DOCKER_IMAGE = "smartpark-php"
        DOCKER_TAG = "${BUILD_NUMBER}"
        ECR_REPO = "<your-aws-account-id>.dkr.ecr.<region>.amazonaws.com/smartpark"
    }
    
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/yourusername/smartpark.git',
                    branch: 'main',
                    credentialsId: 'github-credentials'
            }
        }
        
        stage('Code Quality Scan') {
            steps {
                script {
                    // Add SonarQube scan here if configured
                    echo "Running code quality checks..."
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} ."
                    sh "docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest"
                }
            }
        }
        
        stage('Push to Docker Registry') {
            steps {
                withCredentials([string(credentialsId: 'DOCKER_HUB_USERNAME', variable: 'DOCKER_USER'),
                                 string(credentialsId: 'DOCKER_HUB_PASSWORD', variable: 'DOCKER_PASS')]) {
                    script {
                        sh "echo ${DOCKER_PASS} | docker login -u ${DOCKER_USER} --password-stdin"
                        sh "docker push ${DOCKER_IMAGE}:${DOCKER_TAG}"
                        sh "docker push ${DOCKER_IMAGE}:latest"
                    }
                }
            }
        }
        
        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([string(credentialsId: 'KUBECONFIG_CONTENT', variable: 'KUBECONFIG_BASE64')]) {
                    script {
                        // Decode and create kubeconfig
                        sh "echo ${KUBECONFIG_BASE64} | base64 -d > kubeconfig"
                        sh "kubectl --kubeconfig=kubeconfig set image deployment/smartpark-php smartpark-php=${DOCKER_IMAGE}:${DOCKER_TAG} -n smartpark"
                        sh "kubectl --kubeconfig=kubeconfig rollout status deployment/smartpark-php -n smartpark"
                    }
                }
            }
        }
    }
    
    post {
        success {
            echo "Deployment successful!"
        }
        failure {
            echo "Pipeline failed!"
        }
    }
}
