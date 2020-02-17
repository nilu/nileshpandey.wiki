1. Install Elastic Beanstalk CLI following [this](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install-osx.html).

2. Go to project root directory and run `eb init`

3. Select an existing EB environment to push to. Do **NOT** use CodeCommit<sup>tm</sup>

4. To deploy, use command `eb deploy`

5. To ssh to instance, use command `eb ssh`

6. Log files are located at `/var/log/`

