pipeline{
    agent any
    stages{
        stage('building'){
            steps{
                sh 'docker compose -f docker-compose.yaml build'
            }
        }
        
    stage('ruuning the build'){
        steps{
            sh 'docker compose -f docker-compose.yaml up -d'
        }
    }
    }
}

