
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code obtained from GitHub'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t bizdesk .'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker rm -f bizdesk-test || true
                    docker run -d --name bizdesk-test bizdesk
                    sleep 3
                    docker exec bizdesk-test wget -q --spider http://localhost/
                    docker rm -f bizdesk-test
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f bizdesk || true
                    docker run -d --name bizdesk \
                    -p 8081:80 \
                    --restart unless-stopped \
                    bizdesk
                '''
            }
        }
    }

    post {
        success {
            echo 'BizDesk deployment successful!'
        }
        failure {
            echo 'Deployment failed!'
        }
    }
}
