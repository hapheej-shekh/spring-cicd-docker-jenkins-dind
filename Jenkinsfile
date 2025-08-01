pipeline {
    agent any

    environment {
        IMAGE_NAME = 'sheikhitech/docker-jenkins-dind-image'
        DOCKER_CREDENTIALS_ID = 'dockerhub-creds'
		DOCKER_HOST = 'tcp://dind:2375'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/hapheej-shekh/spring-cicd-docker-jenkins-dind.git'
            }
        }

        stage('Build JAR') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    dockerImage = docker.build("${IMAGE_NAME}:${BUILD_NUMBER}")
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', "${DOCKER_CREDENTIALS_ID}") {
                        dockerImage.push()
                        dockerImage.push("latest")
                    }
                }
            }
        }

        stage('Deploy Locally') {
            steps {
                sh '''
                docker stop docker-jenkins-dind-image || true
                docker rm docker-jenkins-dind-image || true
				
                # Run the new container
                docker run -d -p 9090:8082 --name docker-jenkins-dind-image ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        success {
            echo '🚀 Deployment Success!'
        }
        failure {
            echo '❌ Build failed!'
        }
    }
}
