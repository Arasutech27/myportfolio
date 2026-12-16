pipeline {
  agent any
  environment {
    IMAGE = "DOCKERHUB_USERNAME/portfolio"
    K8S_HOST = "SERVER2_IP"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build Image') {
      steps { sh "docker build -t $IMAGE:${BUILD_NUMBER} -t $IMAGE:latest ." }
    }
    stage('Push Image') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'U', passwordVariable: 'P')]) {
          sh '''
            echo $P | docker login -u $U --password-stdin
            docker push $IMAGE:${BUILD_NUMBER}
            docker push $IMAGE:latest
          '''
        }
      }
    }
    stage('Deploy to K8s') {
      steps {
        sshagent(['k8s-ssh']) {
          sh '''
            scp -o StrictHostKeyChecking=no k8s/deployment.yaml ubuntu@$K8S_HOST:/home/ubuntu/
            ssh -o StrictHostKeyChecking=no ubuntu@$K8S_HOST "
              sudo k3s kubectl apply -f /home/ubuntu/deployment.yaml &&
              sudo k3s kubectl set image deployment/portfolio portfolio=$IMAGE:${BUILD_NUMBER} &&
              sudo k3s kubectl rollout status deployment/portfolio"
          '''
        }
      }
    }
  }
}
