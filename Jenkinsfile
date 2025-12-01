pipeline {
    agent { 
        label 'main'
    }

    stages {
        stage('Checkout Source Code') {
            steps {
                checkout scm 
            }
        }

        stage('Commit History Check') {
            steps {
                sh 'git log -5 --pretty=oneline' // Shows the last 5 commits
            }
        }

        stage('Environment Info') {
            steps {
                echo "Building branch: ${env.BRANCH_NAME}"
            }
        }
    }
}
