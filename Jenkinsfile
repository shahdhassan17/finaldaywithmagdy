pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        DEPLOY_ENV   = "${env.BRANCH_NAME == 'main' ? 'production' : (env.BRANCH_NAME == 'stg' ? 'staging' : (env.BRANCH_NAME == 'dev' ? 'dev' : 'unknown'))}"
        DOCKER_IMAGE = 'shahd1792/finaldaywithmagdy'
        ENV_TAG      = "${env.BRANCH_NAME == 'main' ? 'latest' : (env.BRANCH_NAME == 'stg' ? 'staging' : 'dev')}"
        BUILD_TAG_ID = "${env.BRANCH_NAME}-${env.BUILD_NUMBER}"
        DOCKERHUB    = credentials('dockerhub-creds')
    }

    stages {
        stage('Check Environment') {
            steps {
                script {
                    echo "Branch: ${env.BRANCH_NAME}"
                    echo "Environment: ${env.DEPLOY_ENV}"
                    if (env.DEPLOY_ENV == 'unknown') {
                        error("Branch ${env.BRANCH_NAME} is not mapped to any environment. Allowed branches: dev, stg, main")
                    }
                }
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running tests on ${DEPLOY_ENV}'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${DOCKER_IMAGE}:${BUILD_TAG_ID} -t ${DOCKER_IMAGE}:${ENV_TAG} .
                '''
            }
        }

        stage('Approval') {
            when {
                allOf {
                    branch 'main'
                    environment name: 'DEPLOY_ENV', value: 'production'
                }
            }
            steps {
                input message: 'Push image and deploy to production?', ok: 'Approve'
            }
        }

        stage('Docker Push') {
            steps {
                sh '''
                    echo "$DOCKERHUB_PSW" | docker login -u "$DOCKERHUB_USR" --password-stdin
                    docker push ${DOCKER_IMAGE}:${BUILD_TAG_ID}
                    docker push ${DOCKER_IMAGE}:${ENV_TAG}
                '''
            }
        }

        stage('Deploy to Dev') {
            when {
                allOf {
                    branch 'dev'
                    environment name: 'DEPLOY_ENV', value: 'dev'
                }
            }
            steps {
                sh 'echo Deploying ${DOCKER_IMAGE}:${BUILD_TAG_ID} to DEV'
            }
        }

        stage('Deploy to Staging') {
            when {
                allOf {
                    branch 'stg'
                    environment name: 'DEPLOY_ENV', value: 'staging'
                }
            }
            steps {
                sh 'echo Deploying ${DOCKER_IMAGE}:${BUILD_TAG_ID} to STAGING'
            }
        }

        stage('Smoke Test') {
            when {
                environment name: 'DEPLOY_ENV', value: 'staging'
            }
            steps {
                sh 'echo Running smoke tests on staging'
            }
        }

        stage('Deploy to Production') {
            when {
                allOf {
                    branch 'main'
                    environment name: 'DEPLOY_ENV', value: 'production'
                }
            }
            steps {
                sh 'echo Deploying ${DOCKER_IMAGE}:${BUILD_TAG_ID} to PRODUCTION'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded on ${env.DEPLOY_ENV}"
        }
        failure {
            echo "Pipeline failed on branch ${env.BRANCH_NAME}"
        }
        always {
            script {
                try {
                    sh 'docker logout || true'
                    cleanWs()
                } catch (err) {
                    echo "Cleanup skipped: ${err.getMessage()}"
                }
            }
        }
    }
}
