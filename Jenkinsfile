pipeline {
    agent any

    stages {

        // ===== FRONTEND BUILD =====
        stage('Build Frontend') {
            steps {
                dir('Frontend') {
                    bat 'npm install'
                    bat 'npm run build'
                }
            }
        }

        // ===== FRONTEND DEPLOY =====
        stage('Deploy Frontend to Tomcat') {
            steps {
                bat '''
                if exist "C:\\Program Files\\Apache Software Foundation\\Tomcat 9.8\\webapps\\expense-tracker" (
                    rmdir /S /Q "C:\\Program Files\\Apache Software Foundation\\Tomcat 9.8\\webapps\\expense-tracker"
                )
                mkdir "C:\\Program Files\\Apache Software Foundation\\Tomcat 9.8\\webapps\\expense-tracker"
                xcopy /E /I /Y Frontend\\dist\\* "C:\\Program Files\\Apache Software Foundation\\Tomcat 9.8\\webapps\\expense-tracker"
                '''
            }
        }

        // ===== BACKEND BUILD =====
        stage('Build Backend') {
            steps {
                dir('backend') {
                    bat 'mvn clean package'
                }
            }
        }

        // ===== BACKEND DEPLOY =====
        stage('Deploy Backend to Tomcat') {
            steps {
                bat '''
                if exist "C:\\Program Files\\Apache Software Foundation\\Tomcat 9.8\\webapps\\ExpenseTrackerApplication.war" (
                    del /Q "C:\\Program Files\\Apache Software Foundation\\Tomcat 9.8\\webapps\\ExpenseTrackerApplication.war"
                )
                if exist "C:\\Program Files\\Apache Software Foundation\\Tomcat \\webapps\\ExpenseTrackerApplication" (
                    rmdir /S /Q "C:\\Program Files\\Apache Software Foundation\\Tomcat 9.8\\webapps\\ExpenseTrackerApplication"
                )
                copy "backend\\target\\*.war" "C:\\Program Files\\Apache Software Foundation\\Tomcat 9.8\\webapps\\"
                '''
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
