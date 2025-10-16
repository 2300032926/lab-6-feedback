pipeline {
    agent any

    environment {
        TOMCAT_HOME = "C:\\Program Files\\Apache Software Foundation\\Tomcat 10.1\\webapps"
        FRONTEND_CONTEXT = "feedbackform"        // Frontend URL path
        BACKEND_WAR_NAME = "Myspringbootproject.war"  // Backend URL path
    }

    stages {

        // ===== FRONTEND BUILD =====
        stage('Build Frontend') {
            steps {
                dir('frontend/Feedbackform') {
                    bat 'npm install'
                    bat 'npm run build'
                }
            }
        }

        // ===== FRONTEND DEPLOY =====
        stage('Deploy Frontend to Tomcat') {
            steps {
                bat """
                if exist "%TOMCAT_HOME%\\%FRONTEND_CONTEXT%" (
                    rmdir /S /Q "%TOMCAT_HOME%\\%FRONTEND_CONTEXT%"
                )
                mkdir "%TOMCAT_HOME%\\%FRONTEND_CONTEXT%"
                xcopy /E /I /Y frontend\\Feedbackform\\dist\\* "%TOMCAT_HOME%\\%FRONTEND_CONTEXT%"
                """
            }
        }

        // ===== BACKEND BUILD =====
        stage('Build Backend') {
            steps {
                dir('backend/Feedbackform') {
                    bat 'mvn clean package'
                }
            }
        }

        // ===== BACKEND DEPLOY =====
        stage('Deploy Backend to Tomcat') {
            steps {
                bat """
                if exist "%TOMCAT_HOME%\\%BACKEND_WAR_NAME%" (
                    del /Q "%TOMCAT_HOME%\\%BACKEND_WAR_NAME%"
                )
                if exist "%TOMCAT_HOME%\\%BACKEND_WAR_NAME:~0,-4%" (
                    rmdir /S /Q "%TOMCAT_HOME%\\%BACKEND_WAR_NAME:~0,-4%"
                )
                copy "backend\\Feedbackform\\target\\*.war" "%TOMCAT_HOME%\\%BACKEND_WAR_NAME%"
                """
            }
        }

    }

    post {
        success {
            echo 'Deployment Successful!'
        }
        failure {
            echo 'Pipeline Failed.'
        }
    }
}
