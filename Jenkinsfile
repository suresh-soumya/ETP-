pipeline {
    agent any

    environment {
        IMAGE_NAME = 'devsecops-etp-app'
        APP_SECRET = credentials('app-api-key')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Source Code & Dependency Analysis') {
            steps {
                sh 'pip-audit -r requirements.txt -f json -o pip-audit-report.json || true'
            }
        }
        stage('Secret Usage Verification') {
            steps {
                sh 'echo "Using injected secret length: ${#APP_SECRET}"'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }
        stage('Docker Image Vulnerability Scan (Trivy)') {
            steps {
                sh "trivy image --format json -o trivy-report.json ${IMAGE_NAME}:${BUILD_NUMBER}"
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*-report.json', allowEmptyArchive: true
        }
        success {
            echo 'DevSecOps Pipeline passed with security reports archived!'
        }
    }
}
