pipeline {
    agent any

    environment {
        ARTIFACTORY_URL = 'https://trial2qnjjwy.jfrog.io/artifactory'
        ARTIFACTORY_REPO = 'firmware-release-generic-local'
        ARTIFACT_PATH = "firmware/${env.BUILD_NUMBER}" // Versioned by build number
    }

    stages {
        stage('Build') {
            steps {
                echo "🏗️ Starting build process..."
                sh 'dos2unix build.sh || true'
                sh 'chmod +x build.sh'
                sh './build.sh'
                echo "✅ Build completed. Generated files:"
                sh 'ls -lh build/'
            }
        }

        stage('Prepare Artifactory Folder') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'jfrog-creds',
                    usernameVariable: 'JFROG_USER',
                    passwordVariable: 'JFROG_TOKEN'
                )]) {
                    script {
                        echo "📂 Creating Artifactory folder if it doesn't exist..."
                        def folderUrl = "$ARTIFACTORY_URL/$ARTIFACTORY_REPO/$ARTIFACT_PATH/"
                        def createFolderCmd = """
                            curl -f -u $JFROG_USER:$JFROG_TOKEN -X PUT "$folderUrl"
                        """
                        def status = sh(script: createFolderCmd, returnStatus: true)
                        if (status == 0) {
                            echo "✅ Folder created or already exists: $folderUrl"
                        } else {
                            echo "⚠️ Folder creation failed. It may already exist. Continuing..."
                        }
                    }
                }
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
                                curl -f -L -u $JFROG_USER:$JFROG_TOKEN -T $file \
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
