pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }
        stage('Build') {
    steps {
        bat 'where python'
        bat 'python --version'
        bat 'python test.py'
    }
}

        stage('Build') {
            steps {
                bat 'python --version'
                bat 'python -m py_compile test.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Python tests'
                bat 'python test.py'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
    }
}
