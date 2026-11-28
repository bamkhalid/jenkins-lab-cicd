pipeline {
    agent any

    // ============================================================
    // VARIABLES D'ENVIRONNEMENT (équivalent au bloc variables)
    // ============================================================
    environment {
        PIP_CACHE_DIR = "${WORKSPACE}/.cache/pip"
    }

    // ============================================================
    // OPTIONS : conserve les builds, timeout
    // ============================================================
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 15, unit: 'MINUTES')
    }

    // ============================================================
    // STAGES : build -> lint -> test -> deploy
    // ============================================================
    stages {
        stage('Build') {
            steps {
                echo 'Compilation du code Python...'
                sh 'python3 -m compileall app.py'
                echo "Utilisateur Jenkins = ${env.BUILD_USER_ID ?: 'inconnu'}"
                echo "Branche = ${env.BRANCH_NAME}"
                echo "Commit = ${env.GIT_COMMIT?.take(8)}"
                echo 'Build terminé.'
            }
        }

	stage('Lint') {
            steps {
                echo 'Vérification du style avec flake8...'
                // 1. Créer l'environnement virtuel
        	sh 'python3 -m venv .venv'
        	// 2. Installer les dépendances DANS le venv (pas le pip3 global)
        	sh '.venv/bin/pip install -r requirements.txt --cache-dir $PIP_CACHE_DIR'
        	// 3. Utiliser le flake8 du venv
        	// sh '.venv/bin/flake8 app.py test_app.py --max-line-length=100'
            }
	}

	stage('Test') {
            steps {
                echo 'Exécution des tests avec pytest...'
        	// Utiliser directement le pytest installé dans le venv
        	sh '.venv/bin/pytest test_app.py -v --junitxml=report.xml --cov=app --cov-report=term'
            }
            post {
                always {
            	    junit 'report.xml'
            	    archiveArtifacts artifacts: 'report.xml, .coverage', fingerprint: true
        	}
            }
	}

        stage('Deploy') {
           // when {
             //   branch 'main'
            //}
            steps {
                // Équivalent de when: manual
                input message: 'Déployer en production ?', ok: 'Déployer'
                echo "Déploiement depuis la branche ${env.BRANCH_NAME}..."
                echo 'Déploiement simulé terminé.'
            }
        }
    }

    // ============================================================
    // POST : actions finales
    // ============================================================
    post {
        success {
            echo 'Pipeline terminée avec succès !'
        }
        failure {
            echo 'La pipeline a échoué.'
        }
        always {
            cleanWs()
        }
    }
}
