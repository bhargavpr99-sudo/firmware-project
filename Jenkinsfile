pipeline {
    agent any

    environment {
        // Artifactory details - set in Jenkins credentials
        ART_USER = credentials('jfrog-user')   // username credential ID
        ART_API_KEY = credentials('jfrog-api-key') // API key credential ID
        ART_URL = "https://trial2qnjjwy.jfrog.io/artifactory/firmware-release-generic-local"
        FIRMWARE_FILE = "myfirmware-15.bin"
    }

    stages {
        stage('Checkout SCM') {
            steps {
                checkout([$class: 'GitSCM',
                          branches: [[name: '*/master']],
                          userRemoteConfigs: [[
                              url: 'https://github.com/bhargavpr99-sudo/firmware-project.git',
                              credentialsId: 'github-creds'
                          ]]
                ])
            }
        }

        stage('Build Firmware') {
            steps {
                sh '''
                    mkdir -p build
                    cd build
                    cmake ..
                    make
                '''
            }
        }

        stage('Upload to Artifactory') {
            steps {
                script {
                    def maxRetries = 3
                    def attempt = 1
                    def success = false

                    while (attempt <= maxRetries && !success) {
                        echo "Uploading artifact (Attempt: ${attempt})..."
                        def status = sh(
                            script: """curl -L -u ${ART_USER}:${ART_API_KEY} -T build/${FIRMWARE_FILE} ${ART_URL}/firmware/${FIRMWARE_FILE} -w %{http_code} -o /dev/null""",
                            returnStdout: true
                        ).trim()

                        if (status == '200' || status == '201') {
                            echo "Upload succeeded!"
                            success = true
                        } else {
                            echo "Upload failed with HTTP code: ${status}"
                            if (attempt < maxRetries) {
                                echo "Retrying in 5 seconds..."
                                sleep 5
                            }
                            attempt++
                        }
                    }

                    if (!success) {
                        error("Max retries reached. Upload failed.")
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
