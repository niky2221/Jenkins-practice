pipeline {
    agent any 

    stages {
        stage('build') {
            steps {
                echo "hello Jenkins"
            }
        }
        stage('test') {
            steps {
                script {
                    sh """
                        echo "hello all"
                    """
                }
            }
        }
    }
}