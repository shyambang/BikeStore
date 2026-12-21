
pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out Bike Store website'
                checkout scm
            }
        }

        stage('Check Website Files') {
            steps {
                dir('test') {
                    sh '''
                        echo "Checking website files..."
                        ls -la

                        test -f Dockerfile
                        test -f index.html
                        test -f style.css
                        test -f script.js

                        echo "All website files found successfully!"
                    '''
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('test') {
                    sh 'docker build -t bikestore:latest .'
                }
            }
        }

        stage('Remove Old Container') {
            steps {
                sh '''
                    docker rm -f bikestore-container || true
                '''
            }
        }

        stage('Deploy Bike Store') {
            steps {
                sh '''
                    docker run -d \
                    --name bikestore-container \
                    -p 8080:80 \
                    --restart unless-stopped \
                    bikestore:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker ps
                    docker images
                '''
            }
        }
    }

    post {
        success {
            echo 'Bike Store website deployed successfully!'
        }

        failure {
            echo 'Bike Store deployment failed!'
        }
    }
}

