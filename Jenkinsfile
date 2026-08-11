pipeline {

    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKER_IMAGE = 'shaunjohnmathew/fastapi-hello-world'
        DOCKER_TAG = "${BUILD_NUMBER}"
        DOCKER_CREDENTIALS = 'dockerhub-credentials'
        GITHUB_CREDENTIALS = 'github-credentials'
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
                    echo "Creating Python virtual environment..."

                    python3 -m venv venv

                    . venv/bin/activate

                    python -m pip install --upgrade pip
                    pip install -r requirements.txt

                    echo "Dependencies installed successfully."
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    . venv/bin/activate

                    python -m py_compile app.py

                    echo "FastAPI application syntax check passed."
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
                            -Dsonar.projectKey=fastapi-hello-world \
                            -Dsonar.projectName="FastAPI Hello World" \
                            -Dsonar.sources=. \
                            -Dsonar.sourceEncoding=UTF-8 \
                            -Dsonar.python.version=3.11
                        """
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    echo "Building Docker image..."

                    docker build \
                        -t ${DOCKER_IMAGE}:${DOCKER_TAG} \
                        -t ${DOCKER_IMAGE}:latest \
                        .

                    echo "Docker image built successfully."
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: "${DOCKER_CREDENTIALS}",
                            usernameVariable: 'DOCKER_USERNAME',
                            passwordVariable: 'DOCKER_PASSWORD'
                        )
                    ]) {
                        sh '''
                            echo "$DOCKER_PASSWORD" | docker login \
                                -u "$DOCKER_USERNAME" \
                                --password-stdin

                            docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
                            docker push ${DOCKER_IMAGE}:latest

                            docker logout
                        '''
                    }
                }
            }
        }

        stage('Update Deployment File') {
            steps {
                script {

                    withCredentials([
                        usernamePassword(
                            credentialsId: "${GITHUB_CREDENTIALS}",
                            usernameVariable: 'GITHUB_USERNAME',
                            passwordVariable: 'GITHUB_TOKEN'
                        )
                    ]) {

                        sh '''
                            echo "Updating Kubernetes deployment..."

                            sed -i "s|image: .*|image: ${DOCKER_IMAGE}:${DOCKER_TAG}|" \
                                k8s/deployment.yaml

                            git config user.name "Jenkins"
                            git config user.email "jenkins@localhost"

                            git add k8s/deployment.yaml

                            if git diff --cached --quiet; then
                                echo "No deployment changes."
                            else
                                git commit -m "Update FastAPI image tag to ${DOCKER_TAG} [skip ci]"

                                git config credential.helper store

                                printf "https://%s:%s@github.com\\n" \
                                    "$GITHUB_USERNAME" \
                                    "$GITHUB_TOKEN" > ~/.git-credentials

                                git push origin HEAD:main

                                rm -f ~/.git-credentials
                                git config --unset credential.helper || true
                            fi
                        '''
                    }
                }
            }
        }
    }

    post {

        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }

        always {
            sh 'rm -rf venv || true'
            cleanWs()
        }
    }
}
