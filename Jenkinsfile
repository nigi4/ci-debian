def CRON="H H * H *"
def extraDepends="autoconf-archive"

dockerfileTail = script {
    def matcher = JOB_NAME.toLowerCase() =~ /\/rva(\d{2})\//
    matcher.find() ? "-rva${matcher.group(1)}" : '-rva22'
}

pipeline {
    environment {
	GITEA_KEY = credentials('gitea-sync')
    }
    triggers {
	cron(CRON)
    }
    agent {
	dockerfile {
		filename 'scripts/Dockerfile'
		label 'k1'
		args "--add-host community-ci.openruyi.cn:10.255.60.151"
		additionalBuildArgs "--build-arg PKG=${env.JOB_BASE_NAME} --build-arg extraDepends='${extraDepends}' --build-arg dockerfileTail=${dockerfileTail}"
	}
    }
    stages {
        stage('Update Mirror') {
            steps {
		sh '''
			curl -X POST "https://community-ci.openruyi.cn/api/v1/repos/mirror/$JOB_BASE_NAME/mirror-sync" -H "Authorization: token $GITEA_KEY_PSW" -H "Content-Type: application/json"
		'''
	    }
        }
        stage('Clone') {
            steps {
		sh "sh -x scripts/clone.sh"
            }
        }
        stage('Build') {
            steps {
		sh "sh -x scripts/build.sh"
            }
        }
        stage('Test') {
            steps {
		sh "sh -x scripts/test.sh"
            }
        }
    }
}
