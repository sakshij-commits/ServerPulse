pipeline {

    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                dir('serverpulse-backend') {
                    sh 'docker build -t serverpulse-backend .'
                }
            }
        }

        stage('Restart Container') {
            steps {
                sh '''
                docker stop serverpulse-backend || true
                docker rm serverpulse-backend || true

                docker run -d -p 5000:5000 \
                --restart unless-stopped \
                --env-file /root/ServerPulse/serverpulse-backend/.env \
                --name serverpulse-backend \
                serverpulse-backend
                '''
            }
        }

        stage('Deploy Frontend') {
            steps {
                sh '''
                sudo rm -rf /var/www/html/*
                sudo cp -r serverpulse-frontend/* /var/www/html/
                '''
            }
        }
    }
}
