pipeline {
  agent any

  tools {
    nodejs 'nodejs-22-6-0'
  }

  environment {
    MONGO_URI = 'mongodb+srv://supercluster.d83jj.mongodb.net/superData'
    MONGO_USERNAME = credentials('mongo-db-username')
    MONGO_PASSWORD = credentials('mongo-db-password')
  }

  stages {
    stage('Install Dependencies') {
      steps {
        sh 'npm install --no-audit'
      }
    }

    stage('NPM Dependency Audit') {
          steps {
            sh 'npm audit --audit-level=critical || true'
          }
    }

    stage('Unit Testing') {
        steps {
          sh 'npm test'
        }
      }

    stage('Code Coverage') {
      steps {
        catchError(buildResult: 'SUCCESS', message: 'Oops! it will be fixed in futher releases', stageResult: 'UNSTABLE') {
            sh 'npm run coverage'
        }
      }
    }
    stage('Build Docker Image') {
        steps {
          script {
            sh 'docker build -t kodekloud-hub:5000/solar-system:${GIT_COMMIT} .'
          }
        }
    }  
    stage('Trivy Scan') {
       steps {
          script {
            sh '''
            trivy image kodekloud-hub:5000/solar-system:$GIT_COMMIT \
            --severity HIGH,CRITICAL \
            --exit-code 0 \
            --format json -o trivy-image-CRITICAL-results.json
            '''
          }
       }
    } 
    stage('Publish Image - DockerHub') {
        steps {
          withDockerRegistry([ credentialsId: 'docker-hub-credentials', url: 'http://kodekloud-hub:5000' ]){
            sh 'docker push kodekloud-hub:5000/solar-system:$GIT_COMMIT'
          }    
        }
    }
    stage('Localstack - AWS S3') {
      steps {
        withAWS(credentials: 'localstack-aws-credentials', endpointUrl: 'http://localhost:4566', region: 'us-east-1') {
          sh  '''
              ls -ltr
              mkdir reports-$BUILD_ID
              cp -rf coverage/ reports-$BUILD_ID/
              cp test-results.xml trivy*.* reports-$BUILD_ID/
              ls -ltr reports-$BUILD_ID/
            '''
          s3Upload(
              file: "reports-$BUILD_ID", 
              bucket:'solar-system-jenkins-reports-bucket', 
              path:"jenkins-$BUILD_ID/",
              pathStyleAccessEnabled: true
          )
        }
      }
    }
    stage('Deploy to VM') {
      steps {
        script {
           sshagent(credentials: ['vm-dev-deploy-instance']) {
           sh '''
           ssh -o StrictHostKeyChecking=no root@node01 "
           if sudo docker ps -a | grep -q 'solar-system'; then
             echo 'Container found. Stopping...'
             sudo docker stop 'solar-system' && sudo docker rm 'solar-system'
             echo 'Container stopped and removed.'
           fi
           sudo docker run --name solar-system \
           -e MONGO_URI=$MONGO_URI \
           -e MONGO_USERNAME=$MONGO_USERNAME \
           -e MONGO_PASSWORD=$MONGO_PASSWORD \
           -p 3000:3000 -d kodekloud-hub:5000/solar-system:$GIT_COMMIT
           "
           '''
          }
       }
    }
  }
 
}
   post {
      always {

        junit allowEmptyResults: true, stdioRetention: '', testResults: 'test-results.xml'

        publishHTML([allowMissing: true, alwaysLinkToLastBuild: true, keepAll: true, reportDir: 'coverage/lcov-report', reportFiles: 'index.html', reportName: 'Code Coverage HTML Report', reportTitles: '', useWrapperFileDirectly: true])
sh 'trivy convert --format template --template "/usr/local/share/trivy/templates/html.tpl" --output trivy-image-CRITICAL-results.html trivy-image-CRITICAL-results.json'
            publishHTML([allowMissing: true, alwaysLinkToLastBuild: true, keepAll: true, reportDir: "./", reportFiles: "trivy-image-CRITICAL-results.html", reportName: "Trivy Image Critical Vul Report", reportTitles: "", useWrapperFileDirectly: true])
      }
    }
}
