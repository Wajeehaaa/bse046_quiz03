// Jenkinsfile for the Java Project (main branch)

pipeline {
    // 1. Define the agent (where the pipeline runs)
    agent any

    // 2. Define environment variables if needed (optional)
    environment {
        // Define any necessary environment variables here, e.g., JAVA_HOME
    }

    // 3. Define the stages of the build process
    stages {
        stage('Initialize and Checkout') {
            steps {
                echo 'Starting Jenkins Pipeline for the main branch (Java).'
                // In a Multibranch Pipeline, checkout is typically handled automatically
            }
        }

        stage('Compile Java Code') {
            steps {
                echo 'Compiling HelloWorld.java...'
                // Use the shell (sh) command to compile the Java file
                // This creates the HelloWorld.class file
                sh 'javac HelloWorld.java'
            }
        }

        stage('Run Java Program') {
            steps {
                echo 'Executing the Java program...'
                // Use the shell (sh) command to run the compiled class
                sh 'java HelloWorld'
            }
        }
    }
    
    // 4. Define post-build actions (optional)
    post {
        success {
            echo 'Java Build and Execution: SUCCESS!'
        }
        failure {
            echo 'Java Build and Execution: FAILED!'
        }
    }
}