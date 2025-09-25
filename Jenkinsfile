pipeline {
    agent any

    environment {
        PYTHON = '/usr/bin/python3'
        VENV = 'venv'
        NODEJS_HOME = tool name: 'NodeJS', type: 'NodeJSInstallation'
        PATH = "${env.NODEJS_HOME}/bin:${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'git@github.com:Gruzdo4ek/Django_game.git'
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                    sh 'npm run build'
                }
                sh 'cp -r frontend/dist/* backend/static/'
            }
        }

        stage('Setup Backend') {
            steps {
                dir('backend') {
                    sh '''
                        ${PYTHON} -m venv ${VENV}
                        source ${VENV}/bin/activate
                        pip install -r requirements.txt
                    '''
                }
            }
        }

        stage('Run Tests') {
            steps {
                dir('backend') {
                    sh '''
                        source ${VENV}/bin/activate
                        python manage.py test
                    '''
                }
            }
        }

        stage('Migrate & Collectstatic') {
            steps {
                dir('backend') {
                    sh '''
                        source ${VENV}/bin/activate
                        python manage.py migrate
                        python manage.py collectstatic --noinput
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    systemctl restart gunicorn
                    systemctl reload nginx
                '''
            }
        }
    }
}
