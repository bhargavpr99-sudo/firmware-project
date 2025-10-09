pipeline {
    agent any

    environment {
        ARTIFACTORY_URL = 'https://trial2qnjjwy.jfrog.io/artifactory'
        ARTIFACTORY_REPO = 'firmware-release-generic-local'
        BUILD_VERSIONED_BIN = "myfirmware-${env.BUILD_NUMBER}.bin"
        BUILD_VERSIONED_ELF = "myfirmware-${env.BUILD_NUMBER}.elf"
    }

    stages {
        stage('Build') {
            steps {
                echo "🏗️ Starting build process..."
                sh 'dos2unix build.sh || true'   // optional, ignore if dos2unix not installed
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

                        // Rename files for versioning
                        sh "cp build/myfirmware.bin build/${BUILD_VERSIONED_BIN}"
                        sh "cp build/myfirmware.elf build/${BUILD_VERSIONED_ELF}"

                        def filesToUpload = ["build/${BUILD_VERSIONED_BIN}", "build/${BUILD_VERSIONED_ELF}"]

                        for (file in filesToUpload) {
                            def fileName = file.tokenize('/').last()
                            def uploadCmd = """
                                curl -f -L -u $JFROG_USER:$JFROG_TOKEN -T $file \
                                "$ARTIFACTORY_URL/$ARTIFACTORY_REPO/$fileName"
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
                archiveArtifacts artifacts: 'build/myfirmware-*', fingerprint: true
            }
        }
    }

    post {
        always {
            echo "🔚 Pipeline finished with status: ${currentBuild.currentResult}"
        }
    }
}
