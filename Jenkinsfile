pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK25'
    }

    stages {

        // Stage 1: Checkout source code
        stage('Checkout') {
            steps {
                slackSend(
                    channel: 'C0CU4DET2F5',
                    color: '#439FE0',
                    message: "🚀 *STARTED:* Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] has started.\n<${env.BUILD_URL}|View Build>"
                )

                git branch: 'main',
                    url: 'https://github.com/vvce24cse0470-ship-it/ven.git',
                    credentialsId: 'Github-Token'

                echo 'Source code downloaded successfully'
            }
        }

        // Stage 2: Build the application
        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        // Stage 3: Execute test cases
        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        // Stage 4: Package the application
        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }

        // Stage 5: Run the application
        stage('Run Application') {
            steps {
                bat 'mvn exec:java -Dexec.mainClass="com.example.app.App"'
            }
        }
    }

    post {
        success {
            slackSend(
                channel: 'C0CU4DET2F5',
                color: 'good',
                message: "✅ *SUCCESS:* Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] built and ran successfully.\n<${env.BUILD_URL}|View Build>"
            )
        }
        failure {
            slackSend(
                channel: 'C0CU4DET2F5',
                color: 'danger',
                message: "❌ *FAILURE:* Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] failed.\n<${env.BUILD_URL}console|View Console Logs>"
            )
        }
        unstable {
            slackSend(
                channel: 'C0CU4DET2F5',
                color: 'warning',
                message: "⚠️ *UNSTABLE:* Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] finished with test warnings or failures.\n<${env.BUILD_URL}|View Build>"
            )
        }
    }
}


