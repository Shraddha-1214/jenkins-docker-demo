pipeline {
    agent any

    environment {
        IMAGE_NAME = "jenkins-docker-demo"
        CONTAINER_NAME = "jenkins_docker_demo"
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo "Cloning repository..."
                git branch: 'main', url: 'https://github.com/USERNAME/jenkins-docker-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                bat "docker build -t %IMAGE_NAME% ."
            }
        }

        stage('Run Docker Container') {
            steps {
                echo "Running Docker container..."
                bat """
                    docker stop %CONTAINER_NAME% || exit 0
                    docker rm %CONTAINER_NAME% || exit 0
                    docker run -d --name %CONTAINER_NAME% -p 8080:8080 %IMAGE_NAME%
                """
            }
        }
    }

    post {
        success {
            echo '✅ App built and running in Docker!'
        }
        failure {
            echo '❌ Something went wrong.'
        }
    }
}
