
pipeline {
    agent any

    environment {
        PYTHON = 'C:/Users/student/AppData/Local/Python/bin/python.exe'
        IMAGE_NAME = 'student-demo-app'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Checking Python Installation'
                bat '"%PYTHON%" --version'

                echo 'Compiling Python Application'
                bat '"%PYTHON%" -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker Image'
                bat 'docker build -t %IMAGE_NAME% .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Checking Docker Image'
                bat 'docker images %IMAGE_NAME%'
            }
        }
    }

    post {
        success {
            echo 'PIPELINE EXECUTED SUCCESSFULLY!'
        }

        failure {
            echo 'PIPELINE FAILED! CHECK CONSOLE OUTPUT.'
        }
    }
}
