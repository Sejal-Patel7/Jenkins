pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                // This step pulls code automatically if hooked up to GitHub
                echo 'Pulling latest code from repository...'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Flask API Docker Image...'
                // Builds the exact same image we did manually
                sh 'docker build -t flask-simple-api:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                echo 'Deploying Flask API...'
                // Stops any old container running on port 5000 first, then runs the new one
                sh 'docker stop flask-app || true'
                sh 'docker rm flask-app || true'
                sh 'docker run -d -p 5000:5000 --name flask-app flask-simple-api:latest'
            }
        }
    }
}