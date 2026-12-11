pipeline {

    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        S3_BUCKET = 'jenkins-ai-investigator-sanket-2026'
        APP_NAME = 'employee-app'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/SanketThawari-Dev/jenkins-ai-failure-investigator.git'
            }
        }

        stage('Build') {
            steps {
                sh '''#!/bin/bash
                set -o pipefail
                mvn clean package 2>&1 | tee build.log
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''#!/bin/bash
                set -o pipefail
                docker build -t employee-app:latest . 2>&1 | tee -a build.log
                '''
            }
        }

        stage('Docker Test') {
            steps {
                sh '''
                docker images employee-app
                '''
            }
        }
    }

    post {

        failure {

            echo 'Pipeline failed. Uploading logs to S3.'

            sh '''
            BUILD_ID="${BUILD_NUMBER}"
            TIMESTAMP=$(date -u +%Y%m%dT%H%M%SZ)

            aws s3 cp build.log \
            "s3://${S3_BUCKET}/incoming/${APP_NAME}/build-${BUILD_ID}-${TIMESTAMP}.log" \
            --region "${AWS_REGION}"
            '''

        }

        success {

            echo 'Pipeline completed successfully.'

        }

    }
}
