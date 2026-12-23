
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    options {
        timestamps()
    }

    environment {
        STAGING_DIR = '/Users/Shared/Jenkins/staging/Food-Delivery-App-'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        stage('Validation') {
            steps {
                echo 'Validating application files'

                sh '''
                    set -e

                    if [ ! -f index.html ]; then
                        echo "Application file is missing"
                        exit 1
                    fi

                    grep -qi "Food Delivery Application" index.html
                    grep -qi "Pizza" index.html
                    grep -qi "Burger" index.html

                    echo "Application validation successful"
                '''
            }
        }

        stage('Build and Package') {
            steps {
                echo 'Creating application package'

                sh '''
                    set -e

                    rm -f food-delivery.zip
                    zip -r food-delivery.zip index.html

                    echo "Application package created"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip',
                                 fingerprint: true
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Deploying application to staging'

                sh '''
                    set -e

                    mkdir -p "$STAGING_DIR"

                    for item in "$STAGING_DIR"/* "$STAGING_DIR"/.[!.]* "$STAGING_DIR"/..?*; do
                        if [ -e "$item" ] || [ -L "$item" ]; then
                            rm -rf "$item"
                        fi
                    done

                    unzip -o food-delivery.zip -d "$STAGING_DIR"

                    echo "Deployment to staging successful"
                '''
            }
        }

        stage('Smoke Testing') {
            steps {
                echo 'Checking staging deployment'

                sh '''
                    set -e

                    if [ ! -f "$STAGING_DIR/index.html" ]; then
                        echo "Staging deployment failed"
                        exit 1
                    fi

                    grep -qi "Food Delivery Application" "$STAGING_DIR/index.html"
                    grep -qi "Pizza" "$STAGING_DIR/index.html"
                    grep -qi "Burger" "$STAGING_DIR/index.html"

                    echo "Staging smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Application deployed and verified in staging.'
        }

        failure {
            echo 'FAILURE: Pipeline execution failed. Check Console Output.'
        }
    }
}
