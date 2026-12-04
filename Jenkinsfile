pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting Flask source code from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv venv
                    ./venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Deploy Flask') {
            steps {
                echo 'Deploying Flask application'
               sh 'sudo /usr/local/bin/deploy-flask "$WORKSPACE"'
            }
        }
    }
}
