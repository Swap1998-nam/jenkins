pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo '🔨 Building the application...'
                sh 'echo "Build stage completed"'
            }
        }

        stage('Test') {
            steps {
                echo '🧪 Running tests...'
                sh 'echo "Test stage completed"'
            }
        }

        stage('Deploy') {
            steps {
                echo '🚀 Deploying application...'
                sh 'echo "Deploy stage completed"'
            }
        }
    }

    post {
        success {
            echo '✅ Build successful'
        }
        failure {
            echo '❌ Build failed'
        }
    }
}
