pipeline {
    agent any

    environment {
        DEPLOY_ENV = 'dev'
        EXPECTED_BRANCH = 'dev'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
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
                sh 'echo Running tests'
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
                sh 'echo Deploying to DEV'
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
