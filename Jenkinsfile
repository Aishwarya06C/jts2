pipeline {
    agent any

    tools {
        // CHANGE TO THE EXACT NAMES IN JENKINS
        jdk 'JDK17'
        maven 'Maven'
    }

    environment {

        // CHANGE TO YOUR DOCKER HUB USERNAME/REPOSITORY
        DOCKER_REPO = 'ai5hu/jts'
    }

    stages {

        // 1. FETCH PROJECT FROM GITHUB
        stage('Checkout SCM') {
            steps {
                checkout scm
                echo 'Source code fetched'
            }
        }

        // 2. MAVEN VALIDATION
        stage('Maven Validate') {
            steps {
                sh 'mvn validate'
            }
        }

        // 3. BUILD AND TEST
        stage('Maven Clean Package') {
            steps {
                sh 'mvn clean package'
            }
        }

        // 4. JUNIT TEST RESULTS
        stage('JUnit Test Results') {
            steps {
                junit '**/target/surefire-reports/*.xml'
            }
        }

       
        // 6. BUILD DOCKER IMAGE
        stage('Docker Image Build') {
            steps {
                echo 'Building Docker Image'

                sh 'docker build -t "$DOCKER_REPO:$BUILD_NUMBER" .'
            }
        }

        // 7. TAG DOCKER IMAGE
        stage('Docker Image Tag') {
            steps {
                echo 'Tagging Docker Image'

                sh 'docker tag "$DOCKER_REPO:$BUILD_NUMBER" "$DOCKER_REPO:latest"'
            }
        }

        // 8. PUSH IMAGE TO DOCKER HUB
        stage('Push to Docker Hub') {
            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'YOUR_DOCKER_CREDENTIAL_ID',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {

                    sh '''
                        set +x
                        set -e

                        echo "$DOCKER_PASSWORD" | docker login \
                        --username "$DOCKER_USERNAME" --password-stdin

                        docker push "$DOCKER_REPO:$BUILD_NUMBER"

                        docker push "$DOCKER_REPO:latest"

                        docker logout
                    '''
                }
            }
        }
    }

    // FINAL STATUS
    post {
        success {
            echo 'Docker image pushed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
