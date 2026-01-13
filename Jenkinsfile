pipeline {
  agent any

  environment {
    IMAGE_NAME = "gitops-demo"
    IMAGE_TAG  = "v${BUILD_NUMBER}"
    GITOPS_REPO = "https://github.com/sharmaviky/gitops-manifests.git"
  }

  stages {

    stage('Checkout Code') {
      steps {
        checkout scm
      }
    }

    stage('Build Docker Image') {
      steps {
        sh '''
          docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
          minikube image load ${IMAGE_NAME}:${IMAGE_TAG}
        '''
      }
    }

    stage('Update GitOps Repo') {
      steps {
        withCredentials([string(credentialsId: 'github-token', variable: 'GITHUB_TOKEN')]) {
          sh '''
            rm -rf gitops-manifests
            git clone https://${GITHUB_TOKEN}@github.com/sharmaviky/gitops-manifests.git
            cd gitops-manifests
            sed -i "s|image: ${IMAGE_NAME}:.*|image: ${IMAGE_NAME}:${IMAGE_TAG}|\" deployment.yaml
            git config user.email "jenkins@local"
            git config user.name "jenkins"
            git add deployment.yaml
            git commit -m "Update image to ${IMAGE_TAG}"
            git push origin main
          '''
        }
      }
    }
  }
}
