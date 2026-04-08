pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/your-username/devops-project.git'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t devops-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f devops-container || true'
                sh 'docker run -d -p 3000:3000 --name devops-container devops-app'
            }
        }
    }
}
