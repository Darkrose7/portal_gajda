
pipeline {
    agent { 
      label 'agent_gajda' 
    }

    parameters {
        choice(
            name: 'SRODOWISKO',
            choices: ['TEST', 'PROD'],
            description: 'Srodowisko wdrozenia'
        )

        string(
            name: 'WERSJA',
            defaultValue: '',
            description: 'Numer budowania do wdrozenia na PROD'
        )
    }

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Pobranie kodu') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                deleteDir()
                checkout scm
            }
        }

        stage('Walidacja') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                sh 'ansible-galaxy collection install -r requirements.yml'
                sh 'ansible-playbook wdrozenie_portalu.yml --syntax-check'
                sh 'ansible-lint'
            }
        }

        stage('Przygotowanie paczki') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                sh '''
                    COMMIT=$(git rev-parse --short HEAD)
                    DATA=$(date -Iseconds)

                    cat > strona/version.json <<EOF
{
    "build": "${BUILD_NUMBER}",
    "commit": "${COMMIT}",
    "data": "${DATA}"
}
EOF

                    tar -czf portal-${BUILD_NUMBER}.tar.gz \
                        strona/ \
                        wdrozenie_portalu.yml \
                        zadania/ \
                        inventory.yml \
                        ansible.cfg

                    echo "Zawartosc version.json:"
                    cat strona/version.json

                    echo "Zawartosc paczki:"
                    tar -tzf portal-${BUILD_NUMBER}.tar.gz
                '''
            }
        }
        stage('Wdrozenie na TEST') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                sh '''
                    mkdir -p paczka
                    tar -xzf portal-${BUILD_NUMBER}.tar.gz -C paczka
                '''

                dir('paczka') {
                    ansiblePlaybook(
                        playbook: 'wdrozenie_portalu.yml',
                        inventory: 'inventory.yml',
                        credentialsId: 'deploy-ssh',
                        limit: 'test'
                    )
                }
            }
        }
    }
}
