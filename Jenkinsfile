// Jenkinsfile
pipeline {
    agent any 

    // Define options to set a short build display name
    options {
        skipStages()
    }

    stages {
        stage('Checkout Source Code') {
            steps {
                // Checkout the repository. For Multibranch, this happens implicitly 
                // on the correct branch, but explicitly checking out SCM is safer
                checkout scm 
            }
        }

        stage('Commit History Check') {
            steps {
                // Run the git log command
                sh 'git log -5 --pretty=oneline' // Shows the last 5 commits
            }
        }

        stage('Environment Info') {
            steps {
                // Example of using the current branch name
                echo "Building branch: ${env.BRANCH_NAME}"
                // You could place a build command here: sh './gradlew build'
            }
        }
    }
}
