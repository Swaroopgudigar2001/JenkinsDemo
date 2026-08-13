pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Java application...'
                bat 'javac student.java'
            }
        }

        stage('Run') {
            steps {
                echo 'Running Java application...'
                bat 'java student'
            }
        }

    }
}