def testPortalu(adres, wersja, srodowisko) {
    withEnv([
        "PORTAL_URL=${adres}",
        "OCZEKIWANA_WERSJA=${wersja}",
        "OCZEKIWANE_SRODOWISKO=${srodowisko}"
    ]) {
        retry(5) {
            sleep time: 5, unit: 'SECONDS'

            sh '''
                python3 - <<'PY'
import os
import json
import urllib.request

url = os.environ["PORTAL_URL"]
wersja = os.environ["OCZEKIWANA_WERSJA"]
srodowisko = os.environ["OCZEKIWANE_SRODOWISKO"]

def pobierz(sciezka):
    with urllib.request.urlopen(url + sciezka, timeout=10) as r:
        if r.status != 200:
            raise RuntimeError(f"Niepoprawny HTTP: {r.status}")
        return r.read().decode("utf-8")

strona = pobierz("/")
assert "Gajda" in strona, "Brak nazwiska na stronie"
print("[OK] Strona glowna")

health = pobierz("/health").strip()
assert health == "OK", "Niepoprawny health"
print("[OK] Health")

version = json.loads(pobierz("/version.json"))
assert version["build"] == wersja, "Niepoprawny numer budowania"
print("[OK] Numer budowania:", version["build"])

env = json.loads(pobierz("/srodowisko.json"))
assert env["srodowisko"] == srodowisko, "Niepoprawne srodowisko"
print("[OK] Srodowisko:", env["srodowisko"])

print("Wszystkie testy zakonczone sukcesem")
PY
            '''
        }
    }
}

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
        copyArtifactPermission('portal_gajda')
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
                        credentialsId: 'jenkins',
                        limit: 'test'
                    )
                }
            }
        }
        stage('Testy na TEST') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                script {
                    testPortalu(
                        'http://10.0.60.102',
                        env.BUILD_NUMBER,
                        'TEST'
                    )
                }
            }
        }
        stage('Archiwizacja paczki') {
            when {
                expression { params.SRODOWISKO == 'TEST' }
            }
            steps {
                archiveArtifacts(
                    artifacts: "portal-${env.BUILD_NUMBER}.tar.gz",
                    fingerprint: true,
                    onlyIfSuccessful: true
                )
            }
        }
        stage('Sprawdzenie parametrow PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                script {
                    if (!currentBuild.getBuildCauses(
                        'hudson.model.Cause$UserIdCause'
                    )) {
                        error('Wdrozenie PROD musi byc uruchomione recznie!')
                    }

                    if (!(params.WERSJA ==~ /[1-9][0-9]*/)) {
                        error('Podaj poprawny numer budowania w parametrze WERSJA!')
                    }
                }
            }
        }
        stage('Pobranie paczki PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                deleteDir()

                copyArtifacts(
                    projectName: 'portal_gajda',
                    selector: specific("${params.WERSJA}"),
                    filter: "portal-${params.WERSJA}.tar.gz",
                    fingerprintArtifacts: true,
                    optional: false
                )

                sh '''
                    mkdir -p paczka
                    tar -xzf "portal-${WERSJA}.tar.gz" -C paczka
                '''
            }
        }
        stage('Zatwierdzenie wdrozenia PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                script {
                    def commit = sh(
                        script: '''
                            python3 -c 'import json; print(json.load(open("paczka/strona/version.json"))["commit"])'
                        ''',
                        returnStdout: true
                    ).trim()

                    def wersjaPaczki = sh(
                        script: '''
                            python3 -c 'import json; print(json.load(open("paczka/strona/version.json"))["build"])'
                        ''',
                        returnStdout: true
                    ).trim()

                    if (wersjaPaczki != params.WERSJA) {
                        error('Numer budowania w paczce jest niepoprawny!')
                    }

                    timeout(time: 30, unit: 'MINUTES') {
                        input(
                            message: "Czy zatwierdzasz wdrozenie na PROD?\\n" +
                                    "Wersja: ${wersjaPaczki}\\n" +
                                    "Commit: ${commit}",
                            ok: 'Wdroz na PROD'
                        )
                    }
                }
            }
        }
        stage('Wdrozenie na PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                dir('paczka') {
                    ansiblePlaybook(
                        playbook: 'wdrozenie_portalu.yml',
                        inventory: 'inventory.yml',
                        credentialsId: 'deploy-ssh',
                        limit: 'prod'
                    )
                }
            }
        }
        stage('Testy na PROD') {
            when {
                expression { params.SRODOWISKO == 'PROD' }
            }
            steps {
                script {
                    testPortalu(
                        'http://10.0.60.103',
                        params.WERSJA,
                        'PROD'
                    )
                }
            }
        }
    }
    post {
        failure {
            mail(
                to: 'mateuszgajda77@wp.pl',
                subject: "BLAD: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
    Niepowodzenie potoku Jenkins.

    Zadanie: ${env.JOB_NAME}
    Numer budowania: ${env.BUILD_NUMBER}
    Srodowisko: ${params.SRODOWISKO}
    Wersja: ${params.WERSJA}
    Status: ${currentBuild.currentResult}

    Logi:
    ${env.BUILD_URL}console
    """
            )
        }
    }
}
