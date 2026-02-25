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

        stage('Build JAR') {
            steps {
                bat 'mvnw.cmd clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t springboot-jenkins-demo .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d -p 8082:8082 springboot-jenkins-demo'
            }
        }
    }
}