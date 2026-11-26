// Jenkins pipeline untuk API (Express).
// Node 22 sudah terpasang di image Jenkins (lihat jenkins/Dockerfile di project lokal).
pipeline {
  agent any

  options {
    timestamps()
    timeout(time: 10, unit: 'MINUTES')
    disableConcurrentBuilds()
  }

  environment {
    CI = 'true'
  }

  stages {
    stage('Install') {
      steps {
        sh 'npm ci'
      }
    }

    stage('Unit Test') {
      steps {
        sh 'NODE_ENV=test npm test -- --ci'
      }
    }

    stage('Deploy') {
      // Hanya deploy dari branch main
      when { branch 'main' }
      steps {
        echo 'TODO: isi langkah deploy (mis. docker build/push atau ssh ke server)'
      }
    }
  }

  post {
    success { echo 'Pipeline sukses' }
    failure { echo 'Pipeline gagal' }
    always  { cleanWs() }
  }
}
