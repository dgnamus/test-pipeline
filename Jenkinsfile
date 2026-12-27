def gv
CODE_CHANGES = false

pipeline {
    agent any

    tools {
        maven 'maven-3.10'
    }

    parameters {
        choice(name: 'MOOD', choices: ['Happy', 'Srednio', 'Sad'], description: 'Pick something')
    }

    stages {
        stage('init') {
            steps {
                script {
                    gv = load "script.groovy"
                }
            }
        }
        stage('Build') {
            when {
                expression {
                    CODE_CHANGES == true
                }
            }
            steps {
                script {
                    gv.function()
                }
                echo 'Building..'                
            }
        }
        stage('Test') {
            steps {
                echo 'Testing..'
                sh 'mvn --version'
            }
        }
        stage('Deploy') {
            when {
                expression {
                    GIT_BRANCH == 'main' 
                }
            }
            steps {
                echo 'Deploying....'
            }
        }
    }

    post {
        always {
            echo 'This will always show after...'
            echo MOOD
        }
        failure {
            echo 'But this will probably never show'
        }
    }
}
