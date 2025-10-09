
pipeline {
    agent any

    environment {
        ARTIFACTORY_URL = 'https://trial2qnjjwy.jfrog.io/artifactory'
        ARTIFACTORY_REPO = 'firmware-release-generic-local'
        FOLDER = 'firmware'
        BUILD_BIN = "myfirmware-${env.BUILD_NUMBER}.bin"
        BUILD_ELF = "myfirmware-${env.BUILD_NUMBER}.elf"
        RETRIES = 3
        BUILD_TIMEOUT = 20 // minutes
    }

    stages {
        stage('Build') {
            steps {
                echo "🏗️ Starting build process..."
                // Convert line endings if needed
                sh 'dos2unix build.sh || true'
                sh 'chmod +x build.sh'

                // Build with timeout
                timeout(time: env.BUILD_TIMEOUT.toInteger(), unit: 'MINUTES') {
                    sh './build.sh'
                }

                echo "✅ Build completed. Generated files:"
                sh 'ls -lh build/'
            }
        }

        stage('Prepare Files') {
            steps {
                // Copy files with build number
                sh "cp build/myfirmware.bin build/${BUILD_BIN}"
                sh "cp build/myfirmware.elf build/${BUILD_ELF}"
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
                        def files = ["build/${BUILD_BIN}", "build/${BUILD_ELF}"]

                        for (file in files) {
                            def fileName = file.tokenize('/').last()
                            def uploadUrl = "$ARTIFACTORY_URL/$ARTIFACTORY_REPO/$FOLDER/$fileName"
                            def attempt = 0
                            def success = false

                            while (attempt < RETRIES && !success) {
                                attempt++
                                echo "Uploading ${fileName} (Attempt ${attempt}/${RETRIES}) ..."
                                def status = sh(script: "curl -f -L -u $JFROG_USER:$JFROG_TOKEN -T $file $uploadUrl", returnStatus: true)
                                if (status == 0) {
                                    echo "✅ Successfully uploaded ${fileName}"
                                    success = true
                                } else {
                                    echo "⚠️ Upload failed for ${fileName} on attempt ${attempt}"
                                    if (attempt == RETRIES) {
                                        error "❌ Upload failed for ${fileName} after ${RETRIES} attempts. Check URL, folder, or permissions."
                                    } else {
                                        echo "Retrying in 5 seconds..."
                                        sleep 5
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }

        stage('Archive Artifacts') {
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
