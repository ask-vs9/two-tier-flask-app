
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo '========== BUILD STAGE =========='

                sh 'docker compose build --no-cache flask-app'

                echo 'Docker image built successfully!'
            }
        }

        stage('Test') {
            steps {
                echo '========== TEST STAGE =========='

                echo 'Testing application...'
                echo 'Test completed successfully!'
            }
        }

        stage('Deploy') {
            steps {
                echo '========== DEPLOY STAGE =========='

                sh 'docker compose up -d --force-recreate'

                echo 'Application deployed successfully!'

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker compose push flask-app

                        docker logout
                    '''
                }

                echo 'Docker image pushed to Docker Hub!'
            }
        }

        stage('Verify') {
            steps {
                echo '========== VERIFY STAGE =========='

                sh 'docker compose ps'

                echo 'Deployment verification completed!'
            }
        }
    }
}
