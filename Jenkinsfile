
pipeline {
    agent any

    environment {
        IMAGE_NAME = "demo_ci_site"
    }

    stages {
        stage("Build Docker Image") {
            steps {
                sh "docker build --no-cache -t ${IMAGE_NAME}:${env.BUILD_NUMBER} ."
            }
        }

        stage("Deploy Website") {
            steps {
                sh """
                    docker stop demo_ci_container || true
                    docker rm demo_ci_container || true
                    docker run -d --name demo_ci_container --restart=always -p 80:80 ${IMAGE_NAME}:${env.BUILD_NUMBER}
                """
            }
        }
    }

    post {
        success {
            withCredentials([
                string(credentialsId: 'telegram-bot-token', variable: 'TELEGRAM_TOKEN')
            ]) {
                sh '''
                    curl -fsS --max-time 15 \
                        -X POST \
                        "https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage" \
                        -d "chat_id=-1005998724869" \
                        --data-urlencode "text=SUCCESS: demo_ci deployed successfully! Build #${BUILD_NUMBER}. Website: http://192.168.31.245"
                '''
            }
        }

        failure {
            withCredentials([
                string(credentialsId: 'telegram-bot-token', variable: 'TELEGRAM_TOKEN')
            ]) {
                sh '''
                    curl -fsS --max-time 15 \
                        -X POST \
                        "https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage" \
                        -d "chat_id=-1005998724869" \
                        --data-urlencode "text=FAILURE: demo_ci build #${BUILD_NUMBER} failed. Check Jenkins: ${BUILD_URL}"
                '''
            }
        }
    }
}
