pipeline {
    agent any

    environment {
        DEPLOY_ENV = 'staging'
        EXPECTED_BRANCH = 'stg'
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

        stage('Build') {
            steps {
                sh 'echo Building for ${DEPLOY_ENV}'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running unit and integration tests'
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
                sh 'echo Deploying to STAGING'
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
