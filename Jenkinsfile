pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Flask Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
            }
        }

        stage('Docker Build') {
            steps {
                bat '"C:/Users/Admin/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" build -t jenkins-inventory .'
            }
        }
    }
}