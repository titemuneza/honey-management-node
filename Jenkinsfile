pipeline {
  agent any

  parameters {
    string(name: 'DOCKERHUB_NAMESPACE', defaultValue: 'muneza123', description: 'Docker Hub account or organization')
  }

  stages {
    stage('Test') {
      steps {
        sh '''
          set -eu
          node -e "const [major, minor] = process.versions.node.split('.').map(Number); if (major < 22 || (major === 22 && minor < 5)) process.exit(1)"
          npm test
        '''
      }
    }

    stage('Build and push images') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
          sh '''
            set -eu
            printf '%s' "$DOCKER_PASSWORD" | docker login --username "$DOCKER_USERNAME" --password-stdin
            docker build -t "$DOCKERHUB_NAMESPACE/honey-management-backend:$BUILD_NUMBER" ./backend
            docker build -t "$DOCKERHUB_NAMESPACE/honey-management-frontend:$BUILD_NUMBER" ./frontend
            docker push "$DOCKERHUB_NAMESPACE/honey-management-backend:$BUILD_NUMBER"
            docker push "$DOCKERHUB_NAMESPACE/honey-management-frontend:$BUILD_NUMBER"
            docker logout
          '''
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
          sh '''
            set -eu
            kubectl --kubeconfig "$KUBECONFIG_FILE" apply -f k8s/deployment.yaml
            kubectl --kubeconfig "$KUBECONFIG_FILE" -n honey set image deployment/honey-backend \
              backend="$DOCKERHUB_NAMESPACE/honey-management-backend:$BUILD_NUMBER"
            kubectl --kubeconfig "$KUBECONFIG_FILE" -n honey set image deployment/honey-frontend \
              frontend="$DOCKERHUB_NAMESPACE/honey-management-frontend:$BUILD_NUMBER"
            kubectl --kubeconfig "$KUBECONFIG_FILE" -n honey rollout status deployment/honey-backend --timeout=180s
            kubectl --kubeconfig "$KUBECONFIG_FILE" -n honey rollout status deployment/honey-frontend --timeout=180s
          '''
        }
      }
    }
  }
}
