pipeline {
    agent any

    environment {
        SONAR_HOST_URL    = "http://http://18.201.45.23/:9000"
        SONAR_PROJECT_KEY = "flask-app"
    }

    stages {
        stage('SonarQube Scan') {
            steps {
                withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                    sh """
                        docker run --rm \
                        -e SONAR_HOST_URL="${SONAR_HOST_URL}" \
                        -e SONAR_TOKEN="${SONAR_TOKEN}" \
                        -v "${WORKSPACE}:/usr/src" \
                        sonarsource/sonar-scanner-cli \
                        -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                        -Dsonar.sources=. \
                        -Dsonar.exclusions=.venv/**,venv/**,__pycache__/**,**/*.pyc
                    """
                }
            }
        }

        stage('Quality Gate Input') {
            steps {
                input message: "Quality gate pass? Verify at: ${SONAR_HOST_URL}", ok: "Proceed"
            }
        }
    }
}