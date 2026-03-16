pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    stages {
        stage('Подготовка окружения') {
            steps {
                checkout scm

                ansiblePlaybook(
                    playbook: 'ansible/deploy.yml',
                    inventory: 'ansible/inventory/stend1/hosts',
                    credentialsId: 'remote-node-ssh',
                    disableHostKeyChecking: true,
                    colorized: true,
                    extras: '--tags install_docker,clone,files'
                )
            }
        }

        stage('Запуск приложений') {
            steps {
                ansiblePlaybook(
                    playbook: 'ansible/deploy.yml',
                    inventory: 'ansible/inventory/stend1/hosts',
                    credentialsId: 'remote-node-ssh',
                    disableHostKeyChecking: true,
                    colorized: true,
                    extras: '--tags start'
                )
            }
        }
    }

    post {
        success {
            echo 'Развертывание завершено успешно.'
        }
        failure {
            echo 'Во время развертывания произошла ошибка. Проверьте консольный лог Jenkins.'
        }
    }
}
