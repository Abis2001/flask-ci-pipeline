pipeline {
    agent any 
    
    triggers {
	cron('H 9 * * *')
    }

    stages {
	stage('System information') {
	    steps {
	        sh 'hostname'	
	        sh 'whoami'
	        sh 'pwd'
	    }
	}

	stage('application info') {
	    steps {
		echo 'Python Flask CI Project'
                sh 'python3 --version'
                sh 'git --version'
	    }
	}

	stage('Resource check') {
	    steps {
		echo 'Checking server resources'
		sh 'df -h'	
		sh 'free -h'
		sh 'uptime'
	    }
	}

	stage('Archive Report') {
	    steps {
		sh 'hostname > server-info.txt'
		sh 'whoami >> server-info.txt'
		sh 'uptime >> server-info.txt'
		
		archiveArtifacts artifacts: 'server-info.txt'
	   }
	}
    }

}
