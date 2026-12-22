pipeline {
    agent none

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Guard') {
            steps {
                checkUpstreamProjectsStatus()
            }
        }

        stage('Main') {
            agent {
                label "${env.NODE_LABEL}"
            }

            environment {
                MAKE_ARGS = '-j16'
            }

            stages {
                stage('Checkout') {
                    steps {
                        checkout scm
                    }
                }

                stage('Prepare metadata') {
                    steps {
                        prepareDebianMetadata()
                    }
                }

                stage('Source package') {
                    steps {
                        buildDebianSourcePackage('includeVcs': true)
                    }
                }

                stage('Publish source package') {
                    steps {
                        publishAptlyPackages(
                            dirPath: 'tmp_src',
                            glob: '*',
                            suffix: '_source',
                            cleanup: true,
                            credentialsId: env.APTLY_CREDENTIALS_ID
                        )
                    }
                }

                stage('Build package') {
                    steps {
                        buildDebianPackage()
                    }
                }

                stage('Publish package') {
                    steps {
                        publishAptlyPackages(
                            dirPath: '.',
                            glob: '*.deb',
                            suffix: '',
                            cleanup: false,
                            credentialsId: env.APTLY_CREDENTIALS_ID
                        )
                        archiveArtifacts artifacts: '*.deb', fingerprint: true
                    }
                }
            }
        }
    }

    post {
        fixed {
            notifyFixedBuildStatus()
        }

        failure {
            notifyFailureBuildStatus()
        }
    }
}
