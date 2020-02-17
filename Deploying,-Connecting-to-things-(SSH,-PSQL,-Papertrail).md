## Table of Contents
1. [Deploy Process](#deploy-process)
2. [Common SSH Debug](#common-ssh-debug)

## Deploy process
1. From Ansible Directory
    1. `make build_server ENV=[env]` (do once)
    2. `make update_settings ENV=[env]` (do once) (if applicable) 
2. From Web App directory
    1. deploy:
        1. Master: `bundle exec cap [env] deploy`
        2. Branch: `bundle exec cap [env] deploy BRANCH=[branch-name]`

Note: If Step 2 doesn't work, try the steps in this SO answer: https://stackoverflow.com/a/15940055

## SSH into Server
`ssh ubuntu@[ip]` 

## Switch to 'Developer' user
`sudo su - deployer`

## Tail logs
```
cd ~/evichat/current/log/
tail -F *
```
### Papertrail
Our logs are outputted to Papertrail, removing the need to SSH. However, pp commands may not be picked up by Papertrail. Instead use Logger.info().

## Look at environment variables
`cat ~/evichat/current/.env`

## Connect to DB (via CLI)
- Connection info in Ansible Inventory folder
- If first time connecting from new place, will have to open a hole in firewall and add your IP.
    1. login to Amazon
    1. RDS -> Instances -> Select instance (prod/staging)
    1. Select Security Group (there's only 1)
    1. Switch to Inbound tab
    1. Add your IP (https://www.whatismyip.com/)

## Run psql from ubuntu
- psql "postgres://RDS_USERNAME:RDS_PASSWORD@RDS_HOST:5432/postgres"

## Common SSH Debug  
- eval "$(ssh-agent -s)"
- ssh-add -K ~/.ssh/id_rsa
