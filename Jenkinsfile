pipeline { 
    agent { 
        docker { 
            image 'maven:3.9.6-eclipse-temurin-17' 
        } 
    } 
    stages { 
        stage('Checkout') { 
            steps { 
                checkout scm 
            } 
        } 
        stage('Build') { 
            steps { 
                sh 'mvn clean package' 
            } 
        } 
        stage('Run') { 
            steps { 
                sh 'java -jar target/java-maven-1.0-SNAPSHOT.jar' 
            } 
        } 
    } 
} 
