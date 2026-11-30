pipeline
{
    agent any
    stages
    {
        stage("install")
        {
            steps
            {
                sh "sudo yum install httpd -y"
            }
        }
        stage("start")
        {
            steps
            {
                sh "sudo service httpd start"
            }
        }
        stage("deploy")
        {
            steps
            {
                sh "sudo chmod -R 777 /var/www/html/index.html"
            }
        }
    }
}
