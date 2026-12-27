pipeline{
    agent any

    stages{
        stage('Install Tools'){
            sh "sudo apt update"
            sh "sudo apt install nodejs npm -y"
            echo "nodejs and npm installed successfully"
        }

        srage('install dependencies'){
            sh"npm install"
            echo "dependencies installed successfully"
        }

         srage('build'){
            sh"npm run build"
            echo "build successfully"
        }

        
         srage('deploy'){
            sh"sudo cp -r dist/* /var/www/html/"
            sh"sudo systemctl restart ngnix"
            echo "deployment successfully"
        }


    
    }
}