pipeline {
    agent any
    tools {
        maven 'MyMaven'
    }
    stages {
        stage('Code') {
            steps {
                git 'https://github.com/MummojuAravindhSai/dockerwebapp.git'
            }
        }
        stage('Build'){
            steps{
                sh 'mvn clean install'
            }                
        }
        stage('CQA'){
            steps{
                withSonarQubeEnv('MySonar') {
                    sh '''
                       mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                      -Dsonar.projectKey=MyProject \
                      -Dsonar.projectName='MyProject' \
                      -Dsonar.host.url=http://44.202.182.23:9000 \
                      -Dsonar.token=sqp_028c7ac812ccc5fe2af44a6aca29ac17e557f754
                    '''
                }
            }
        }
        stage('Quality Gates'){
            steps{
                waitForQualityGate abortPipeline: true, credentialsId: 'sonar'
            }
        }
        stage('Artifact'){
            steps{
                script{
                    def pom = readMavenPom file: 'pom.xml'
                    def warFile = "target/${pom.artifactId}-${pom.version}.war"
                    nexusArtifactUploader artifacts: [[artifactId: pom.artifactId, classifier: '', file: warFile, type: 'war']], credentialsId: 'nexus', groupId: pom.groupId, nexusUrl: '100.62.78.139:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'myrepo', version: pom.version
                }
            }
        }
        stage('Images for app and db')
        {
            steps{
                sh '''
                cp -r target Docker-app/
                docker build -t myapp:latest Docker-app
                docker build -t dbimage:latest Docker-db
                '''
            }
        }
        stage('Scan')
        {
            steps{
                sh '''
                trivy image --ignore-unfixed --severity HIGH,CRITICAL myapp:latest
                trivy image --ignore-unfixed --severity HIGH,CRITICAL dbimage:latest
                '''
            }
        }
        stage('Run compose')
        {
            steps{
                sh 'docker-compose up -d'
            }
        }
    }
    post {
            always {
                sh 'docker image prune -f'
            }
            success {
                mail to: 'arvindhsai14@gmail.com', subject: "SUCCESS: ${currentBuild.fullDisplayName}", body: "Build ${env.BUILD_NUMBER} succeeded. Logs: ${env.BUILD_URL}"
            }
            failure {
                mail to: 'arvindhsai14@gmail.com', subject: "FAILED: ${currentBuild.fullDisplayName}", body: "Build ${env.BUILD_NUMBER} failed. Logs: ${env.BUILD_URL}"
            }
    }
}
