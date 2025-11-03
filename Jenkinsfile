pipeline {
    agent any  // Use any available Jenkins agent

    tools {
        maven 'Maven'  // Must match the Maven installation name configured in Jenkins (Manage Jenkins → Global Tool Configuration)
    }

    stages {
        stage('Checkout') {
            steps {
                // Clone your GitHub repository (update the URL if needed)
                git branch: 'master', url: 'https://github.com/joginsuprita-20/MavenGuavaApp.git'
            }
        }

        stage('Build') {
            steps {
                // Clean and build the project, create shaded JAR
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                // Run unit tests
                sh 'mvn test'
            }
        }

        stage('Run Application') {
            steps {
                // Run the shaded (fat) JAR built by Maven
                sh 'java -jar target/MyMavenGuavaApp-1.0-SNAPSHOT.jar'
            }
        }
    }

    post {
        success {
            echo '✅ Build and application run successful!'
        }
        failure {
            echo '❌ Build failed! Please check logs.'
        }
    }
}

