pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    environment {
        IMAGE_NAME = 'sinchanaci155/second-ia'
        IMAGE_TAG  = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Sinchana-lokesh/Second-IA.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Cleaning and building Java project'
                bat 'mvn -B clean package'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing JUnit tests'
                bat 'mvn -B test'
            }
        }

        stage('SonarQube & Docker Pipelines') {
            parallel {
                stage('SonarQube Pipeline') {
                    steps {
                        echo 'Running SonarQube Analysis'
                        withSonarQubeEnv('SonarQube') {
                            bat 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=Second-IA'
                        }
                    }
                }

                stage('Docker Hub Pipeline') {
                    steps {
                        echo 'Building Docker image'
                        bat "docker build -t %IMAGE_NAME%:%IMAGE_TAG% -t %IMAGE_NAME%:latest ."

                        echo 'Logging in and pushing image to Docker Hub'
                        withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials1', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                            bat 'echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin'
                            bat "docker push %IMAGE_NAME%:%IMAGE_TAG%"
                            bat "docker push %IMAGE_NAME%:latest"
                            bat 'docker logout'
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution finished.'
        }
        success {
            echo 'Both SonarQube and Docker Hub pipelines succeeded!'
        }
        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }
    }
}
