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

        // ===== BACKEND BUILD =====
        stage('Build Backend') {
            steps {
                dir('backend') {
                    bat 'mvn clean package'
                }
            }
        }
        // ===== DEPLOY (Frontend + Backend) =====
        stage('Deploy to Tomcat') {
            steps {
                bat '''
                @echo off
                REM Path to Tomcat installation - adjust if your Tomcat is elsewhere
                set TOMCAT=C:\Program Files\Apache Software Foundation\Tomcat 9.8

                echo Stopping Tomcat (if running)...
                if exist "%TOMCAT%\\bin\\shutdown.bat" (
                    call "%TOMCAT%\\bin\\shutdown.bat"
                    timeout /t 5 /nobreak >nul
                )

                echo Cleaning previous deployment...
                if exist "%TOMCAT%\\webapps\\expense-tracker" (
                    rmdir /S /Q "%TOMCAT%\\webapps\\expense-tracker"
                )
                if exist "%TOMCAT%\\webapps\\expense-tracker.war" (
                    del /Q "%TOMCAT%\\webapps\\expense-tracker.war"
                )

                echo Deploying frontend (copying dist)...
                mkdir "%TOMCAT%\\webapps\\expense-tracker"
                xcopy /E /I /Y Frontend\\dist\\* "%TOMCAT%\\webapps\\expense-tracker\\" || (
                    echo Failed to copy frontend files & exit /b 1
                )

                echo Locating backend WAR...
                set WARFILE=
                for %%F in (backend\\target\\*.war) do set WARFILE=%%F
                if "%WARFILE%"=="" (
                    echo No WAR produced by backend build in backend\\target && exit /b 1
                )

                echo Copying backend WAR as expense-tracker.war
                copy /Y "%WARFILE%" "%TOMCAT%\\webapps\\expense-tracker.war" || (
                    echo Failed to copy WAR file & exit /b 1
                )

                echo Starting Tomcat...
                if exist "%TOMCAT%\\bin\\startup.bat" (
                    call "%TOMCAT%\\bin\\startup.bat"
                )

                timeout /t 5 /nobreak >nul
                if not exist "%TOMCAT%\\webapps\\expense-tracker\\index.html" (
                    echo WARNING: index.html not found after deploy
                ) else (
                    echo Frontend deployed successfully
                )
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
