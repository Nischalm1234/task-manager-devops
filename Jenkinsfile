pipeline {
    agent any

    environment {
        DOCKERHUB_USERNAME  = 'YOUR_DOCKERHUB_USERNAME'
        IMAGE_NAME          = "${DOCKERHUB_USERNAME}/task-manager"
        IMAGE_TAG           = "latest"
        APP_SERVER_IP       = 'YOUR_APP_SERVER_PRIVATE_IP'
    }

    stages {

        // ─────────────────────────────────────────
        // STAGE 1: Clone Repo
        // ─────────────────────────────────────────
        stage('Checkout') {
            steps {
                echo '📥 Cloning repository from GitHub...'
                checkout scm
                echo '✅ Code pulled successfully'
            }
        }

        // ─────────────────────────────────────────
        // STAGE 2: Build Docker Image
        // ─────────────────────────────────────────
        stage('Build Docker Image') {
            steps {
                echo '🐳 Building Docker image...'
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                sh "docker images | grep task-manager"
                echo '✅ Image built successfully'
            }
        }

        // ─────────────────────────────────────────
        // STAGE 3: Push to DockerHub
        // ─────────────────────────────────────────
        stage('Push to DockerHub') {
            steps {
                echo '📤 Pushing image to DockerHub...'
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh "echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin"
                    sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                    sh "docker logout"
                }
                echo '✅ Image pushed to DockerHub'
            }
        }

        // ─────────────────────────────────────────
        // STAGE 4: Docker Compose on App Server
        // ─────────────────────────────────────────
        stage('Deploy with Docker Compose') {
            steps {
                echo '🚀 Deploying to App Server via SSH...'
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'app-server-ssh',
                    keyFileVariable: 'SSH_KEY'
                )]) {
                    // Copy docker-compose.yml to app server
                    sh """
                        scp -o StrictHostKeyChecking=no -i $SSH_KEY \
                            docker-compose.yml \
                            ubuntu@${APP_SERVER_IP}:/home/ubuntu/task-manager/
                    """

                    // Pull latest image and restart containers
                    sh """
                        ssh -o StrictHostKeyChecking=no -i $SSH_KEY ubuntu@${APP_SERVER_IP} '
                            cd /home/ubuntu/task-manager &&
                            docker pull ${IMAGE_NAME}:${IMAGE_TAG} &&
                            docker-compose down --remove-orphans &&
                            docker-compose up -d &&
                            echo "Containers started, waiting for health..."
                            sleep 25 &&
                            docker-compose ps
                        '
                    """
                }
                echo '✅ Containers are up and running'
            }
        }

        // ─────────────────────────────────────────
        // STAGE 5: Jenkins Runs Integration Tests
        // ─────────────────────────────────────────
        stage('Integration Tests') {
            steps {
                echo '🧪 Running integration tests against live app...'
                sh "pip3 install requests --quiet"
                sh """
                    sed -i 's|http://localhost:5000|http://${APP_SERVER_IP}:5000|g' \
                        tests/test_integration.py
                """
                sh "python3 tests/test_integration.py"
            }
        }
    }

    // ─────────────────────────────────────────
    // Post-build actions
    // ─────────────────────────────────────────
    post {
        success {
            echo """
            ============================================
            🎉 PIPELINE SUCCEEDED!
            App live at: http://${APP_SERVER_IP}:5000
            ============================================
            """
        }
        failure {
            echo '❌ Pipeline failed. Check logs above.'
            withCredentials([sshUserPrivateKey(
                credentialsId: 'app-server-ssh',
                keyFileVariable: 'SSH_KEY'
            )]) {
                sh """
                    ssh -o StrictHostKeyChecking=no -i $SSH_KEY ubuntu@${APP_SERVER_IP} \
                        'cd /home/ubuntu/task-manager && docker-compose logs --tail=50' || true
                """
            }
        }
        always {
            sh "docker image prune -f || true"
        }
    }
}