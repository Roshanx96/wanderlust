```groovy
pipeline {
    agent any

    // =====================================================
    // PARAMETERS
    // =====================================================

    parameters {
        string(
            name: 'FRONTEND_TAG',
            defaultValue: 'latest',
            description: 'Docker tag for frontend image'
        )

        string(
            name: 'BACKEND_TAG',
            defaultValue: 'latest',
            description: 'Docker tag for backend image'
        )

        booleanParam(
            name: 'ENABLE_SECURITY_SCAN',
            defaultValue: true,
            description: 'Enable Trivy and OWASP security scans'
        )
    }

    // =====================================================
    // ENVIRONMENT VARIABLES
    // =====================================================

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')

        DOCKERHUB_USER = 'roshanx'

        FRONTEND_IMAGE = 'roshanx/wanderlust-frontend'
        BACKEND_IMAGE  = 'roshanx/wanderlust-backend'

        DOCKER_BUILDKIT = '1'

        APP_NAME = 'wanderlust'
    }

    // =====================================================
    // PIPELINE OPTIONS
    // =====================================================

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 60, unit: 'MINUTES')
        buildDiscarder(logRotator(
            numToKeepStr: '10',
            artifactNumToKeepStr: '5'
        ))
    }

    stages {

        // =================================================
        // 1. VALIDATE PARAMETERS
        // =================================================

        stage('Validate Parameters') {
            steps {
                script {
                    if (!params.FRONTEND_TAG?.trim()) {
                        error('FRONTEND_TAG is required')
                    }

                    if (!params.BACKEND_TAG?.trim()) {
                        error('BACKEND_TAG is required')
                    }

                    def tagPattern = /^[A-Za-z0-9_][A-Za-z0-9_.-]{0,127}$/

                    if (!(params.FRONTEND_TAG ==~ tagPattern)) {
                        error('Invalid FRONTEND_TAG format')
                    }

                    if (!(params.BACKEND_TAG ==~ tagPattern)) {
                        error('Invalid BACKEND_TAG format')
                    }

                    echo 'Docker image tags validated successfully.'
                }
            }
        }

        // =================================================
        // 2. CHECKOUT SOURCE CODE
        // =================================================

        stage('Checkout') {
            steps {
                git(
                    url: 'https://github.com/Roshanx96/wanderlust.git',
                    branch: 'main'
                )

                script {
                    env.GIT_COMMIT_ID = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    echo "Git Commit: ${env.GIT_COMMIT_ID}"
                }
            }
        }

        // =================================================
        // 3. SECURITY SCANNING
        // =================================================

        stage('Security Scans') {

            when {
                expression {
                    return params.ENABLE_SECURITY_SCAN
                }
            }

            parallel {

                // -----------------------------------------
                // TRIVY FILESYSTEM SCAN
                // -----------------------------------------

                stage('Trivy Filesystem Scan') {
                    steps {
                        sh '''
                            trivy fs \
                                --scanners vuln,misconfig,secret \
                                --severity HIGH,CRITICAL \
                                --exit-code 1 \
                                --format table \
                                .
                        '''
                    }
                }

                // -----------------------------------------
                // OWASP DEPENDENCY CHECK
                // -----------------------------------------

                stage('OWASP Dependency Check') {
                    steps {
                        script {
                            def depCheckHome = tool 'OWASP-Dependency-Check'

                            sh """
                                mkdir -p reports/dependency-check

                                ${depCheckHome}/bin/dependency-check.sh \
                                    --project wanderlust-app \
                                    --scan . \
                                    --format ALL \
                                    --out reports/dependency-check
                            """
                        }
                    }

                    post {
                        always {
                            dependencyCheckPublisher(
                                pattern: 'reports/dependency-check/dependency-check-report.xml'
                            )

                            archiveArtifacts(
                                artifacts: 'reports/dependency-check/*',
                                allowEmptyArchive: true
                            )
                        }
                    }
                }
            }
        }

        // =================================================
        // 4. SONARQUBE ANALYSIS
        // =================================================

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool(
                        name: 'SonarScanner',
                        type: 'hudson.plugins.sonar.SonarRunnerInstallation'
                    )

                    withSonarQubeEnv('SonarQube') {

                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                                -Dsonar.projectKey=wanderlust \
                                -Dsonar.projectName='Wanderlust Application' \
                                -Dsonar.sources=. \
                                -Dsonar.exclusions='**/node_modules/**,**/dist/**,**/build/**,**/coverage/**'
                        """
                    }
                }
            }
        }

        // =================================================
        // 5. QUALITY GATE
        // =================================================

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {

                    script {
                        def qualityGate = waitForQualityGate(
                            abortPipeline: true
                        )

                        echo "SonarQube Quality Gate: ${qualityGate.status}"
                    }
                }
            }
        }

        // =================================================
        // 6. BUILD DOCKER IMAGES
        // =================================================

        stage('Build Docker Images') {
            steps {
                script {

                    echo 'Building Frontend Docker Image...'

                    sh """
                        docker build \
                            --pull \
                            -t ${FRONTEND_IMAGE}:${params.FRONTEND_TAG} \
                            ./frontend
                    """

                    echo 'Building Backend Docker Image...'

                    sh """
                        docker build \
                            --pull \
                            -t ${BACKEND_IMAGE}:${params.BACKEND_TAG} \
                            ./backend
                    """
                }
            }
        }

        // =================================================
        // 7. DOCKER IMAGE SCANNING
        // =================================================

        stage('Trivy Image Scan') {

            when {
                expression {
                    return params.ENABLE_SECURITY_SCAN
                }
            }

            parallel {

                stage('Frontend Image Scan') {
                    steps {
                        sh """
                            trivy image \
                                --severity HIGH,CRITICAL \
                                --exit-code 1 \
                                ${FRONTEND_IMAGE}:${params.FRONTEND_TAG}
                        """
                    }
                }

                stage('Backend Image Scan') {
                    steps {
                        sh """
                            trivy image \
                                --severity HIGH,CRITICAL \
                                --exit-code 1 \
                                ${BACKEND_IMAGE}:${params.BACKEND_TAG}
                        """
                    }
                }
            }
        }

        // =================================================
        // 8. DOCKERHUB LOGIN AND PUSH
        // =================================================

        stage('Push Docker Images') {
            steps {
                script {

                    sh '''
                        echo "$DOCKERHUB_CREDENTIALS_PSW" | \
                        docker login \
                            -u "$DOCKERHUB_CREDENTIALS_USR" \
                            --password-stdin
                    '''

                    try {

                        echo 'Pushing Frontend Image...'

                        sh """
                            docker push ${FRONTEND_IMAGE}:${params.FRONTEND_TAG}
                        """

                        echo 'Pushing Backend Image...'

                        sh """
                            docker push ${BACKEND_IMAGE}:${params.BACKEND_TAG}
                        """

                    } finally {

                        sh 'docker logout || true'
                    }
                }
            }
        }

        // =================================================
        // 9. TRIGGER CD PIPELINE
        // =================================================

        stage('Trigger CD Pipeline') {
            steps {
                script {

                    echo 'Triggering Wanderlust CD Pipeline...'

                    build(
                        job: 'wanderlust-cd',
                        wait: false,
                        parameters: [

                            string(
                                name: 'FRONTEND_TAG',
                                value: params.FRONTEND_TAG
                            ),

                            string(
                                name: 'BACKEND_TAG',
                                value: params.BACKEND_TAG
                            )
                        ]
                    )
                }
            }
        }
    }

    // =====================================================
    // POST BUILD ACTIONS
    // =====================================================

    post {

        success {
            echo '''
            ==========================================
              WANDERLUST CI PIPELINE SUCCESSFUL
            ==========================================
              Frontend Image: ${FRONTEND_IMAGE}
              Backend Image : ${BACKEND_IMAGE}
            ==========================================
            '''
        }

        failure {
            echo '''
            ==========================================
              WANDERLUST CI PIPELINE FAILED
            ==========================================
              Check Jenkins console output.
            ==========================================
            '''
        }

        unstable {
            echo 'Pipeline completed with unstable status.'
        }

        always {
            echo 'CI Pipeline execution completed.'

            sh '''
                docker logout >/dev/null 2>&1 || true
            '''
        }

        cleanup {
            echo 'Performing pipeline cleanup.'
        }
    }
}
```