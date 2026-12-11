
pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven'
    }

    stages {

        stage('Checkout SCM') {
            steps {
                checkout scm
                echo 'Source code fetched'
            }
        }

        stage('Maven Validate') {
            steps {
                sh 'mvn validate'
            }
        }

        stage('Maven Clean Package') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('JUnit Test Results') {
            steps {
                junit '**/target/surefire-reports/*.xml'
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Docker Image'
                sh 'docker build -t ai5hu/jts:3 .'
            }
        }

        stage('Docker Image Tag') {
            steps {
                echo 'Tagging Docker Image'
                sh 'docker tag ai5hu/jts:3 ai5hu/jts:latest'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Pushing Docker Image'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dp',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                        docker push ai5hu/jts:3
                        docker push ai5hu/jts:latest

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker Hub Pipeline Completed Successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
