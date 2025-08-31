```
pipeline {
    agent any

    stages {
        stage('Detect change from repo') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Scan code with sonarqube') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Build image') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Push image') {
            steps {
                echo 'Hello World'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Hello World'
            }
        }
    }
}

```