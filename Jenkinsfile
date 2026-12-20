
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code downloaded from GitHub'
            }
        }

        stage('Check Node and npm') {
            steps {
                sh 'node -v'
                sh 'npm -v'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Build Angular') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Deploy to Nginx') {
            steps {
                sh '''
                    echo "Starting deployment..."

                    test -f dist/AngularJenkinsDemo/browser/index.html

                    find /var/www/angular-app \
                        -mindepth 1 -maxdepth 1 \
                        -exec rm -rf {} +

                    cp -a dist/AngularJenkinsDemo/browser/. \
                        /var/www/angular-app/

                    echo "Deployment completed!"
                    ls -la /var/www/angular-app
                '''
            }
        }
    }
}
