pipeline {
    agent any

    tools {
        maven 'MyMaven'   // must match Jenkins Maven tool name
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Clean Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Run Selenium Tests') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Generate Reports') {
            steps {
                sh 'ls -l target/surefire-reports || true'
            }
        }
    }

    post {

        success {
            echo 'Selenium Tests PASSED'
        }

        failure {
            echo 'Selenium Tests FAILED'
        }

        always {
            echo 'Test execution completed'
            archiveArtifacts artifacts: 'target/surefire-reports/**', allowEmptyArchive: true
        }
    }
}
