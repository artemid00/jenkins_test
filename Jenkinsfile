pipeline {
  agent { label "docker" }
  environment {
    IMAGE_NAME = "currencyapi"
    IMAGE_TAG  = "${env.BUILD_NUMBER}"
  }
  stages {
    stage("============ ls files ===========") {
      steps {  
        echo "ls files in project"
        sh "ls -la"
     }
    }
    stage("=========== build image ==========") {
     steps {
      echo "build image"
      sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
      }
    }
  }
}
