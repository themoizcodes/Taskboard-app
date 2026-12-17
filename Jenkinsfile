pipeline{
    agent {label "vinod"}
    stages{
        stage("code"){
            steps{
                echo "this is clonning the code"
                git url: "https://github.com/themoizcodes/Taskboard-app.git" , branch: "main"
                echo "code Clonnig successful"
            }
        }
        stage("Build"){
            steps{
                echo "this is Building the code"
                
                sh "docker build -t taskboard-frontend ./frontend && docker build -t taskboard-backend ./backend"
            }
        }
        stage("Test"){
            steps{
                echo "this is testing the code"
            }
        }
         stage("push to docker hub"){
            steps{
                echo "this is pushing the image to docker hub"
                withCredentials([usernamePassword(
                    'credentialsId': "dockerhubCred",
                     passwordVariable:"dockerhubPass",
                     usernameVariable:"dockerhubUser")]){
                sh "docker login -u ${env.dockerhubUser} -p ${env.dockerhubPass}"
                sh "docker image tag taskboard-frontend:latest ${env.dockerhubUser}/taskboard-frontend:latest && docker image tag taskboard-backend:latest ${env.dockerhubUser}/taskboard-backend:latest"
                sh "docker push ${env.dockerhubUser}/taskboard-frontend:latest && docker push ${env.dockerhubUser}/taskboard-backend:latest"
                }
            }
        }
        stage("Deploy"){
            steps{
                echo "this is deploying the code"
                sh "docker compose down -v && docker compose up -d"
                echo "yahoooooooo"
            }
        }
        
    }
}