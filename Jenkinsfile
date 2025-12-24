pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                // Git repo checkout
                git credentialsId: 'github', url: 'https://github.com/cooldsachin/CI-with-Jenkins-in-AWS-Demo.git'
            }
        }

        stage('Build') {
            steps {
                // Maven package command
                bat 'mvn package'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage running...'
                // Yahan aap deployment commands dal sakte ho, jaise:
                // bat 'copy target\\*.jar D:\\Deployments\\'
                // ya AWS deploy commands
            }
        }

    } // stages end
} // pipeline end

