pipeline {
    agent { label 'windows-agent' }
    options {
        skipDefaultCheckout(true)
    }
    stages {
        stage('Clean & SUT') {
            steps {
                bat 'if exist PetShopAuto rmdir /S /Q PetShopAuto'
                dir('C:\\D\\Projects\\SES\\Python\\PetShop') {
                    bat 'start /B .venv\\Scripts\\python -m uvicorn app.main:app --port 8000'
                    bat 'ping 127.0.0.1 -n 6 > nul'
                }
            }
        }
        stage('Setup Tests') {
            steps {
                dir('PetShopAuto') {
                    bat 'git clone https://github.com/jirateamadj/PetShopAuto.git .'
                    bat 'npm install'
                    bat 'npx --no-install playwright install chromium'
                }
            }
        }
        stage('Pruebas Paralelas') {
            parallel {
                stage('API Tests') {
                    steps {
                        dir('PetShopAuto') {
                            bat '''
                                set PLAYWRIGHT_BLOB_OUTPUT_FILE=blob-report/report-api.zip
                                npx --no-install playwright test --project=apiProject --reporter=blob
                            '''
                        }
                    }
                }
                stage('UI Tests') {
                    steps {
                        dir('PetShopAuto') {
                            bat '''
                                set PLAYWRIGHT_BLOB_OUTPUT_FILE=blob-report/report-ui.zip
                                npx --no-install playwright test --project=chromeProject --reporter=blob
                            '''
                        }
                    }
                }
            }
        }
    }
    post {
        always {
            script {
                if (fileExists('PetShopAuto')) {
                    dir('PetShopAuto') {
                        bat '''
                            dir blob-report
                            if exist blob-report (
                                npx --no-install playwright merge-reports --reporter=html ./blob-report
                            ) else (
                                echo No blob-report directory found
                            )
                        '''
                    }
                    publishHTML(target: [
                        allowMissing: true,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'PetShopAuto/playwright-report',
                        reportFiles: 'index.html',
                        reportName: 'Playwright Report'
                    ])
                }
            }
            bat 'for /f "tokens=5" %%a in (\'netstat -a -n -o ^| findstr :8000 ^| findstr LISTENING\') do taskkill /F /PID %%a'
        }
    }
}