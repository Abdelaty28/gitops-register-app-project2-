pipeline {
    agent { label "Jenkins-Agent" }

    environment {
        APP_NAME = "register-app"
        DOCKER_USER = "11mahmoud04"
    }

    parameters {
        string(name: 'IMAGE_TAG', defaultValue: '', description: 'Docker image tag from CI')
    }

    stages {
        stage("Cleanup Workspace") {
            steps { cleanWs() }
        }

        stage("Checkout GitOps Repo") {
            steps {
                git branch: 'main',
                    credentialsId: 'github',
                    url: 'https://github.com/Abdelaty28/gitops-register-app-project2-.git'
            }
        }

        stage("Update Deployment Tag") {
            steps {
                sh '''
                    echo "Old image:"
                    grep "image:" deploy.yaml

                    sed -i "s|image: ${DOCKER_USER}/${APP_NAME}:.*|image: ${DOCKER_USER}/${APP_NAME}:${IMAGE_TAG}|" deploy.yaml

                    echo "New image:"
                    grep "image:" deploy.yaml
                '''
            }
        }

        stage("Push Changes to GitHub") {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github',
                                                  usernameVariable: 'GIT_USER',
                                                  passwordVariable: 'GIT_PASS')]) {
                    sh '''
                        git config user.email "jenkins@example.com"
                        git config user.name "jenkins"
                        git add deploy.yaml
                        git commit -m "Update image tag to ${IMAGE_TAG}" || echo "No changes to commit"
                        git push https://${GIT_USER}:${GIT_PASS}@github.com/Abdelaty28/gitops-register-app-project2-.git HEAD:main
                    '''
                }
            }
        }
    }
}
