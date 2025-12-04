pipeline {
    agent any
    
    tools {
        // Assumes JDK and Maven are configured in Jenkins Global Tool Configuration
        jdk 'JDK11'
        maven 'Maven3'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from repository...'
                checkout scm
            }
        }
        stage('Compile') {
            steps {
                echo 'Compiling Java programs...'
                script {
                    if (isUnix()) {
                        sh '''
                            javac HelloWorld.java
                            javac Calculator.java
                            javac PalindromeChecker.java
                            javac FibonacciSeries.java
                            javac PrimeNumber.java
                        '''
                    } else {
                        bat '''
                            javac HelloWorld.java
                            javac Calculator.java
                            javac PalindromeChecker.java
                            javac FibonacciSeries.java
                            javac PrimeNumber.java
                        '''
                    }
                }
                echo 'Compilation completed successfully!'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running basic tests...'
                script {
                    if (isUnix()) {
                        sh 'java HelloWorld'
                    } else {
                        bat 'java HelloWorld'
                    }
                }
                echo 'Tests passed!'
            }
        }
        
        stage('Archive') {
            steps {
                echo 'Archiving compiled class files...'
                archiveArtifacts artifacts: '*.class', fingerprint: true, allowEmptyArchive: true
            }
        }
        
        stage('Clean') {
            steps {
                echo 'Cleaning up compiled files...'
                script {
                    if (isUnix()) {
                        sh 'rm -f *.class'
                    } else {
                        bat 'if exist *.class del *.class'
                    }
                }
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline completed successfully! ✓'
        }
        failure {
            echo 'Pipeline failed! ✗'
        }
        always {
            echo 'Cleaning workspace...'
            cleanWs()
        }
    }
}
