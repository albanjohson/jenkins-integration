pipeline {
  agent {
      label 'jenkins-agent-1'
  }

  stages {
    stage('hello') {
      steps {
        echo 'Hello world from jenkins pipeline!'
      }
    }
    stage('build') {
      steps {
        echo 'build stage executed successfully'
        writeFile file: 'build-info.txt',text: 'Build completed successfully'
        archiveArtifacts artifacts: 'build-info.txt', fingerprint: true
      }
    }
    stage('finish') {
      steps {
        echo 'pipeline completed!'
      }
    }
  }
}
