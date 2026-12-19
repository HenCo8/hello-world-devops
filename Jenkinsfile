pipeline {
    agent any

    environment {
        IMAGE_NAME = 'henco8/hello-world'
        HELM_VALUES = 'helm/hello-world/values.yaml'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build --pull --no-cache \
                        -f Dockerfile.alpine \
                        -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Docker Tag') {
            steps {
                sh '''
                    docker tag \
                        ${IMAGE_NAME}:${BUILD_NUMBER} \
                        ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v trivy-cache:/root/.cache/ \
                        aquasec/trivy:0.76.0 \
                        image \
                        --scanners vuln \
                        --exit-code 1 \
                        --severity HIGH,CRITICAL \
                        ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('DockerHub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest

                        docker logout
                    '''
                }
            }
        }
        stage('Update Helm Image Tag') {
            steps {
                sh '''
                    sed -i \
                        "/^image:/,/^[^ ]/ s/^  tag:.*/  tag: \\"${BUILD_NUMBER}\\"/" \
                        ${HELM_VALUES}

                    echo "Updated Helm image tag:"
                    grep -A3 '^image:' ${HELM_VALUES}
                '''
            }
        }

        stage('Push Helm Update to GitHub') {
            steps {
                withCredentials([
                    gitUsernamePassword(
                        credentialsId: 'github-credentials',
                        gitToolName: 'Default'
                    )
                ]) {
                    sh '''
                        git config user.name "Jenkins"
                        git config user.email "jenkins@localhost"

                        git add ${HELM_VALUES}

                        if git diff --cached --quiet; then
                            echo "No Helm changes to commit."
                        else
                            git commit -m "Update Helm image tag to ${BUILD_NUMBER}"
                            git push origin HEAD:main
                        fi
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
