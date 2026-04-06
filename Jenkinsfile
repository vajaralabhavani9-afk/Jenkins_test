pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Requirements') {
            steps {
                sh '''
                echo "Comparing files..."
                diff requirements.txt expected_requirements.txt
                '''
            }
        }

        stage('Build') {
            steps {
                echo "✅ Build Passed - Files Match"
            }
        }
    }
}
