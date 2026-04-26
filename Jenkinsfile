pipeline {
      agent any

      environment {
          IMAGE_NAME = "redliner240/myapp"
          IMAGE_TAG = "v1"
      }

      stages {
          stage('Login to Docker Hub') {
              steps {
                  withCredentials([usernamePassword(
                      credentialsId: 'dockerhub-creds',
                      usernameVariable: 'DOCKER_USER',
                      passwordVariable: 'DOCKER_TOKEN'
                  )]) {
                      bat "docker logout"
                      bat "echo %DOCKER_TOKEN% | docker login -u %DOCKER_USER%
  --password-stdin"
                  }
              }
          }

          stage('Build Docker Image') {
              steps {
                  bat "docker build -t %IMAGE_NAME%:%IMAGE_TAG% ."
              }
          }

          stage('Push Docker Image') {
              steps {
                  bat "docker push %IMAGE_NAME%:%IMAGE_TAG%"
              }
          }
      }
  }