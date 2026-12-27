pipeline {
    agent any
    environment {
        IMAGE_NAME     = 'python-crud-api'
        CONTAINER_NAME = 'production-api-container'
        VOLUME_NAME    = 'production-api-data'
    }
    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('2. Code Syntax Verification') {
            steps {
                sh '''
                docker run --rm -i python:3.11-slim \
                  python -c "import sys; compile(sys.stdin.read(), 'app.py', 'exec')" \
                  < app.py
                '''
            }
        }
        stage('3. Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$BUILD_NUMBER .'
                sh 'docker tag $IMAGE_NAME:$BUILD_NUMBER $IMAGE_NAME:latest'
                sh 'docker tag $IMAGE_NAME:$BUILD_NUMBER $IMAGE_NAME:$(git rev-parse --short HEAD)'
            }
        }
        stage('4. Automated Deployment') {
            steps {
                sh '''
                docker stop $CONTAINER_NAME || true
                docker rm $CONTAINER_NAME || true
                docker volume create $VOLUME_NAME
                docker run -d --name $CONTAINER_NAME \
                  --network jenkins-net -p 5000:5000 \
                  -v $VOLUME_NAME:/var/lib/backend_data \
                  $IMAGE_NAME:latest
                '''
            }
        }
        stage('5. Health Check') {
            steps {
                sh '''
                curl -fsS --retry 10 --retry-delay 2 \
                  --retry-all-errors \
                  http://$CONTAINER_NAME:5000/health
                '''
                sh 'docker logs --tail 20 $CONTAINER_NAME'
            }
        }
    }
    post {
        success { echo 'Pipeline completed successfully.' }
        failure { echo 'Pipeline failed. Inspect Console Output.' }
    }
}