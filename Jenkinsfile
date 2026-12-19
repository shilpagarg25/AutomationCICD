pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Build App'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing app'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying app'
            }
        }
    }
    post
    {
        always
        {
            emailext body: 'This email is for pipeline status', subject: 'Pipeline STatus', to: 'garg.shilpa011@gmail.com'
        }
    }
}

