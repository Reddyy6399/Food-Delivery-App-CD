pipeline {
    agent any
        triggers {
        pollSCM('H/2 * * * *')
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        STAGING_DIR = "${env.HOME}/Jenkins/staging/Food-Delivery-App-CD"
    }

    stages {

        stage('1. Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        stage('2. Validation') {
            steps {
                echo 'Validating application files'

                sh '''
                    set -e

                    if [ ! -f index.html ]; then
                        echo "Application file is missing"
                        exit 1
                    fi

                    grep -q "Food Delivery Application" index.html
                    grep -q "Pizza" index.html
                    grep -q "Burger" index.html

                    echo "Application validation successful"
                '''
            }
        }

        stage('3. Build and Package') {
            steps {
                echo 'Creating application package'

                sh '''
                    set -e

                    rm -f food-delivery.zip

                    zip food-delivery.zip index.html

                    echo "Application package created"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip',
                                 fingerprint: true
            }
        }

        stage('4. Deploy to Staging') {
            steps {
                echo 'Deploying application to staging'

                sh '''
                    set -e

                    mkdir -p "$STAGING_DIR"

                    unzip -o food-delivery.zip -d "$STAGING_DIR"

                    echo "Deployment to staging successful"
                    echo "Staging directory: $STAGING_DIR"
                '''
            }
        }

        stage('5. Smoke Testing') {
            steps {
                echo 'Checking staging deployment'

                sh '''
                    set -e

                    APP="$STAGING_DIR/index.html"

                    if [ ! -f "$APP" ]; then
                        echo "Staging deployment failed"
                        exit 1
                    fi

                    grep -q "Food Delivery Application" "$APP"
                    grep -q "Pizza" "$APP"
                    grep -q "Burger" "$APP"

                    cmp index.html "$APP"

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