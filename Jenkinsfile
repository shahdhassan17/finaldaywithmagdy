pipeline {
    agent any

    environment {
        DEPLOY_ENV = 'production'
        EXPECTED_BRANCH = 'main'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {
        stage('Check Environment') {
            steps {
                script {
                    echo "Branch: ${env.BRANCH_NAME}"
                    echo "Environment: ${env.DEPLOY_ENV}"
                    if (env.BRANCH_NAME != env.EXPECTED_BRANCH) {
                        error("Branch ${env.BRANCH_NAME} does not match expected branch ${env.EXPECTED_BRANCH}")
                    }
                }
            }
        }

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'echo Building for ${DEPLOY_ENV}'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running full test suite'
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
                input message: 'Deploy to production?', ok: 'Deploy'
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
                sh 'echo Deploying to PRODUCTION'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded on ${env.DEPLOY_ENV}"
        }
        failure {
            echo "Pipeline failed on ${env.DEPLOY_ENV}"
        }
        always {
            cleanWs()
        }
    }
}
