pipeline {
  agent any

  environment {
    ANSIBLE_HOST_KEY_CHECKING = 'False'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Run Ansible Playbook') {
      steps {
        withCredentials([sshUserPrivateKey(credentialsId: 'ansible-ssh-key', keyFileVariable: 'SSH_KEY')]) {
          sh '''
            export ANSIBLE_HOST_KEY_CHECKING=False
            ansible-playbook -i inventory.ini ansible/playbook.yml \
              --key-file $SSH_KEY
          '''
        }
      }
    }
  }

  post {
    success {
      echo "✅ Ansible playbook executed successfully!"
    }
    failure {
      echo "❌ Playbook execution failed!"
    }
  }
}

