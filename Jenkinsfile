pipeline {
    agent any

    environment {
        // Replace with your Artifactory credentials ID from Jenkins credentials store
        ARTIFACTORY_CREDENTIALS = 'jfrog-credentials' 
        // Your repository URL
        ARTIFACTORY_URL = 'https://trial2qnjjwy.jfrog.io/artifactory/firmware-release-generic-local/firmware'
        BUILD_DIR = 'build'
        FIRMWARE_FILE = 'myfirmware-15.bin'
    }

    stages {
        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Build Firmware') {
            steps {
                script {
                    // Create build dir
                    sh "mkdir -p ${BUILD_DIR}"
                    // Run CMake and make
                    sh """
                        cd ${BUILD_DIR}
                        cmake ..
                        make
                    """
                }
            }
        }

        stage('Upload to Artifactory') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: "${ARTIFACTORY_CREDENTIALS}", usernameVariable: 'ART_USER', passwordVariable: 'ART_API_KEY')]) {
                        def maxRetries = 3
                        def attempt = 0
                        def success = false

                        while (attempt < maxRetries && !success) {
                            attempt++
                            echo "Uploading artifact (Attempt: ${attempt})..."
                            def response = sh(
                                script: """
                                    curl -u $ART_USER:$ART_API_KEY -T ${BUILD_DIR}/${FIRMWARE_FILE} \
                                    ${ARTIFACTORY_URL}/${FIRMWARE_FILE} --create-dirs -w "%{http_code}" -o /dev/null
                                """,
                                returnStdout: true
                            ).trim()

                            if (response == "201" || response == "200") {
                                echo "Artifact uploaded successfully!"
                                success = true
                            } else if (response == "409") {
                                error "Artifact already exists. Either rename or enable overwrite in Artifactory."
                            } else if (response == "404") {
                                error "Repository path not found in Artifactory."
                            } else {
                                echo "Upload failed with HTTP code: ${response}"
                                if (attempt == maxRetries) {
                                    error "Max retries reached. Upload failed."
                                } else {
                                    sleep 5
                                }
                            }
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully!"
        }
        failure {
            echo "Pipeline failed. Check logs."
        }
    }
}
