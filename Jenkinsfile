pipeline {
  agent none
  stages {
    stage('Checks') {
      parallel {
        stage("Check leaks") {
          agent {
            docker {
              label "docker"
              image "zricethezav/gitleaks@sha256:c00b6bd0aeb3071cbcb79009cb16a60dd9e0a7c60e2be9ab65d25e6bc8abbb7f"
              args "--entrypoint ''"
            }
          }
          steps {
            echo "============= Search Leaks ============="
            sh 'gitleaks detect --source . --exit-code 1 --redact'
            echo "============= Done ============="
          }
        }
        stage("Lint Code") {
          when {
            anyOf {
              changeset "**/*.go"
              changeset "go.mod"
              changeset "go.sum"
            }
          }
          agent {
            docker {
              label "docker"
              image "golangci/golangci-lint@sha256:72bcd68512b4e27540dd3a778a1b7afd45759d8145cfb3c089f1d7af53e718e9"
            }
          }
          steps {
            echo "============= Lint Code ============"
            sh 'golangci-lint run --output.json.path golang-lint-report.json  ./...'
            echo "============= Lint Done ============"
          }
          post {
            always {
              archiveArtifacts artifacts: 'golang-lint-report.json', allowEmptyArchive: true
            }
          }
        }
      }
    }
  }
}
