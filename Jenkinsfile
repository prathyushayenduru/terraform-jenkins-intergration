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
      sh '/home/prathyu/terraform/1712/terraform init'
    }
  }
    stage('terraform plan') {
      steps {
        sh '/home/prathyu/terraform/1712/terraform plan'
       }
     }
     stage('terraform apply') {
       steps {
         sh '/home/prathyu/terraform/1712/terraform apply'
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
