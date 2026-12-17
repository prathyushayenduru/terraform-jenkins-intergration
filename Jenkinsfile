pipeline {
   agent any 
      stages {
       stage('checkout') {
         steps {
             git branch:'main' , url:'https://github.com/prathyushayenduru/terraform-jenkins-intergration.git'
         }
       }
     stage('terraform init') {
     steps {
      sh 'terraform init'
    }
  }
    stage('terraform plan') {
      steps {
        sh 'terraform plan'
       }
     }
     stage('terraform apply') {
       steps {
         sh 'terraform apply -auto-approve'
        }
       }
     }
}

post {
   success {
      echo 'terraform lifecycle completed'
}
fail {
echo 'terraform lifecycle failed'
}
}
