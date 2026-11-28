
pipeline {
    agent none

    stages {
        stage('Build with Node') {
            agent {
                docker {
                    image 'node:22-alpine'
                }
            }

            environment {
                HOME = '.'
            }

            steps {
                echo 'Building application inside Node container'

                git 'https://github.com/Maham38/jenkins-lab10.git'

                sh 'node --version'
                sh 'npm --version'
                sh 'npm install'
                sh 'npm run build'
                sh 'ls -l dist'

                stash name: 'build-files', includes: 'dist/**'
            }
        }

        stage('Inspect with Alpine') {
            agent {
                docker {
                    image 'alpine:3.20'
                }
            }

            steps {
                echo 'Inspecting build files inside Alpine container'

                unstash 'build-files'

                sh 'ls -l dist'
                sh 'cat dist/build-info.txt'
            }
        }
    }
}
