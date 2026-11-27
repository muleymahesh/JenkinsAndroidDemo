pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    parameters {
        choice(name: 'BUILD_TYPE', choices: ['debug', 'release'], description: 'What to build')
        choice(name: 'DEPLOY_TO', choices: ['none', 'firebase', 'play-internal'], description: 'Where to deploy')
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Unit Tests') {
            steps { bat 'gradlew.bat testDebugUnitTest' }
            post {
                always { junit allowEmptyResults: true, testResults: '**/build/test-results/**/*.xml' }
            }
        }

        stage('Espresso Tests') {
            steps { bat 'gradlew.bat connectedDebugAndroidTest' }
            post {
                always { junit allowEmptyResults: true, testResults: '**/build/outputs/androidTest-results/connected/**/*.xml' }
            }
        }

        stage('Lint') {
            steps { bat 'gradlew.bat lintDebug' }
        }

        stage('Build') {
            steps {
                script {
                    if (params.BUILD_TYPE == 'release') {
                        withCredentials([
                            file(credentialsId: 'android-keystore', variable: 'KEYSTORE_FILE'),
                            string(credentialsId: 'keystore-password', variable: 'KEYSTORE_PASSWORD'),
                            string(credentialsId: 'key-alias', variable: 'KEY_ALIAS'),
                            string(credentialsId: 'key-password', variable: 'KEY_PASSWORD')
                        ]) {
                            bat 'gradlew.bat assembleRelease bundleRelease'
                        }
                    } else {
                        bat 'gradlew.bat assembleDebug'
                    }
                }
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: '**/build/outputs/**/*.apk, **/build/outputs/**/*.aab', fingerprint: true
            }
        }

        stage('Deploy') {
            when { expression { params.DEPLOY_TO != 'none' && params.BUILD_TYPE == 'release' } }
            steps {
                script {
                    // Filled in during Part 6
                    echo "Deploying to ${params.DEPLOY_TO}"
                }
            }
        }
    }

    post {
        success { echo 'Build succeeded' }
        failure { echo 'Build failed. Check the console output.' }
       // always  { cleanWs() }
    }
}