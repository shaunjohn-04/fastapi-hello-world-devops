pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "shaunjohnmathew/fastapi-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
        DOCKER_CREDENTIALS = "dockerhub"
        GIT_REPO = "https://github.com/shaunjohn-04/fastapi-hello-world-devops.git"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m pip install --upgrade pip
                    pip3 install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    python3 -m py_compile app.py
                    echo "FastAPI application syntax check passed"
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('sonarqube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=fastapi-gitops-app \
                            -Dsonar.projectName=FastAPI GitOps App \
                            -Dsonar.sources=. \
                            -Dsonar.sourceEncoding=UTF-8
                        """
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKER_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin

                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}

                        docker logout
                    '''
                }
            }
        }

        stage('Update Deployment File') {
            steps {
                sh '''
                    sed -i "s|image:.*|image: ${DOCKER_IMAGE}:${IMAGE_TAG}|" k8s/deployment.yaml

                    git config user.email "jenkins@localhost"
                    git config user.name "Jenkins"

                    git add k8s/deployment.yaml

                    git commit -m "Update FastAPI image tag to ${IMAGE_TAG} [skip ci]" || true

                    git push origin HEAD:main
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully!"
            echo "Docker image: ${DOCKER_IMAGE}:${IMAGE_TAG}"
            echo "Argo CD will deploy the updated image."
        }

        failure {
            echo "Pipeline failed. Check the stage logs."
        }

        always {
            cleanWs()
        }
    }
}