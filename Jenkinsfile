pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'dos2unix build.sh || true'   // safe if dos2unix missing
                sh 'chmod +x build.sh'
                sh './build.sh'
            }
        }
    }

    post {
        always { echo "Pipeline finished: ${currentBuild.currentResult}" }
    }
}
