pipeline {
  agent any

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
        archieveArtifacts(artifacts: 'build-info.txt', fingerprint: true)
      }
    }
    stage('finish') {
      steps {
        echo 'pipeline completed!'
      }
    }
  }
}
