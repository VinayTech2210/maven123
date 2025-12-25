pipeline
{
    agent any
    stages
    {
      stage('ContinuousDownload')
        {
            steps
            {
                git 'https://github.com/IntelliqDevops/maven.git'
            }
        }
        stage('continuosBuild')
        {
                steps
                {
                  sh 'mvn package'
                }
            }
            }
	    }
