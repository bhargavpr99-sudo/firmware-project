pipeline {
    agent any

    environment {
        // ✅ Update these for your setup
        ARTIFACTORY_URL = 'https://trial2qnjjwy.jfrog.io/artifactory'
        ARTIFACTORY_REPO = 'firmware-release-generic-local'
        ARTIFACT_PATH = "firmware/${env.BUILD_NUMBER}"  // versioned by build number
    }

    stages {
        stage('Build') {
            steps {
                sh 'dos2unix build.sh || true'  // ignore if dos2unix not installed
                sh 'chmod +x build.sh'
                sh './build.sh'
            }
        }

        stage('Upload to JFrog Artifactory') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'jfrog-creds',
                    usernameVariable: 'JFROG_USER',
                    passwordVariable: 'JFROG_TOKEN'
                )]) {
                    sh '''
                        echo "Uploading firmware artifacts to JFrog Artifactory..."

                        curl -L -u $JFROG_USER:$JFROG_TOKEN -T build/myfirmware.bin \
                            "$ARTIFACTORY_URL/$ARTIFACTORY_REPO/$ARTIFACT_PATH/myfirmware.bin"

                        curl -L -u $JFROG_USER:$JFROG_TOKEN -T build/myfirmware.elf \
                            "$ARTIFACTORY_URL/$ARTIFACTORY_REPO/$ARTIFACT_PATH/myfirmware.elf"
                    '''
                }
            }
        }

        stage('Archive Artifacts (Optional)') {
            steps {
                archiveArtifacts artifacts: 'build/myfirmware.*', fingerprint: true
            }
        }
    }

    post {
        always {
            echo "Pipeline finished: ${currentBuild.currentResult}"
        }
    }
}
