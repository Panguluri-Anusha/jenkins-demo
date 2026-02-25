pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Panguluri-Anusha/jenkins-demo.git',
                    credentialsId: 'github'
            }
        }

        stage('Build') {
            steps {
                bat 'mvnw.cmd clean package'
            }
        }

        stage('Run') {
            steps {
                bat 'java -jar target/jenkins-0.0.1-SNAPSHOT.jar'
            }
        }
    }
}