pipeline {
  agent any
  stages {
    stage('commit') {
      steps {
        echo 'commit'
      }
    }

    stage('build stage') {
      steps {
        echo 'build'
      }
    }

    stage('test') {
      steps {
        echo 'test'
      }
    }

    stage('stage') {
      steps {
        echo 'stage'
      }
    }

    stage('deploy') {
      parallel {
        stage('deploy') {
          steps {
            echo 'deploy'
          }
        }

        stage('operate') {
          steps {
            echo 'operate'
          }
        }

      }
    }

  }
}