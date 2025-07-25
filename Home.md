Welcome to the workshop-js-testing-202507 wiki!

```
pipeline {
    agent any

    stages {
        stage('1. Pull data from repository') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-js-testing-202507.git'
            }
        }
        stage('2.API testing with postman and newman') {
            steps {
                sh 'npm install -g newman'
            }
        }
    }
}

```