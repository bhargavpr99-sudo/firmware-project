pipeline {
    agent any

    environment {
        // 🔧 Update your JFrog info here
        ARTIFACTORY_URL = 'https://trial2qnjjwy.jfrog.io/artifactory'
        ARTIFACTORY_REPO = 'firmware-release-generic-local'
        ARTIFACT_PATH = "firmware/${env.BUILD_NUMBER}" // Versioned by build number
    }

    stages {
        stage('Build') {
            steps {
                echo "🏗️ Starting build process..."
                sh 'dos2unix build.sh || true' // Convert line endings if needed
                sh 'chmod +x build.sh'
                sh './build.sh'
                echo "✅ Build completed. Generated files:"
                sh 'ls -lh build/'
            }
        }

        stage('Upload to JFrog Artifactory') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'jfrog-creds',
                    usernameVariable: 'JFROG_USER',
                    passwordVariable: 'JFROG_TOKEN'
                )]) {
                    script {
                        echo "📤 Uploading firmware artifacts to JFrog Artifactory..."

                        def filesToUpload = ['build/myfirmware.bin', 'build/myfirmware.elf']

                        for (file in filesToUpload) {
                            def fileName = file.tokenize('/').last()
                            def uploadCmd = """
                                curl -f -L --create-dirs -u $JFROG_USER:$JFROG_TOKEN -T $file \
                                "$ARTIFACTORY_URL/$ARTIFACTORY_REPO/$ARTIFACT_PATH/$fileName"
                            """
                            echo "Uploading ${fileName} ..."
                            def status = sh(script: uploadCmd, returnStatus: true)
                            if (status != 0) {
                                error "❌ Upload failed for ${fileName}. Check repository URL and permissions."
                            }
                        }

                        echo "✅ All files uploaded successfully."
                    }
                }
            }
        }

        stage('Archive Artifacts (Optional)') {
            steps {
                echo "📦 Archiving build outputs..."
                archiveArtifacts artifacts: 'build/myfirmware.*', fingerprint: true
            }
        }
    }

    post {
        always {
            echo "🔚 Pipeline finished with status: ${currentBuild.currentResult}"
        }
    }
}
