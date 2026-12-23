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
                script{
                  sh """
                    echo "hello all"
                    echo asdd
                  """
                }
            }
        }
        stage('Test2') {
            steps {
                script{
                 sh """
                    echo "Hello, this is test"
                 """
                }
            }
        }
    }
}