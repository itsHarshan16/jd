pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"D:\\python\\python.exe" app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
               
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }
    }
}
Pulling and Docker Registry
------------------------------------------------------------
docker run -d -p 5000:5000 --restart=always --name local-registry registry:2

Check the iamge is pushed in to the Registry
--------------------------------------------------------
http://localhost:5000/v2/student-demo-app/tags/list

python command not found fx
--------------------------------
'C:\\Users\\VVCE\\AppData\\Local\\Programs\\Python\\Python311\\python.exe test.py'

Delete the image and pull from the Registry
------------------------------------------------------------------
docker pull localhost:5000/anil-demo-app:1

#registry create : docker run -d -p 5000:5000 --restart=always --name local-registry registry:2
#to show print : 
docker run --rm localhost:5000/abh-app:2
