# Gitlab-Runner setup - Using AWS-CLI

If you want to setup the gitlab-runner using Aws-Cloudformation then follow these steps.
## Method 1. Create Runner manually by uploading the yaml template.

To make it easy for you to get started with GitLab, here's a list of recommended next steps.

1- login to your gitlab and go to project for which you want to create runner

2- Navigate to settings on the left bottom of page and click on CI/CD

3- Now go to runners option and click expand

4- Click on New project runner ->  enter tag name -> select Run untagged jobs and leave everything default -> Create runner -> Linux.

5- Now copy and save the runner authentication token for future use.

6- Login to your aws account and navigate to cloudformation.

7- upload the template file for gitlab-runner which is "runner.yml" file.

8- when you click next you will be prompt to enter some parameters, like vpc-id, subnet-id, GitLabRunnerToken(runner authentication token) etc. 

9- After entering those parameters you can click next with default options.

10- Finaly your runner will be registered.

## Method 2. Create runner using aws-cli commands

### Step 1: Retrieve Current Caller Identity  

Use this to verify the current profile or role, this command is for developers who can only access the accounts through assume roles :  

```bash  

aws sts get-caller-identity --profile AssumeOnly-Role-<AccountId>  

```  

### Step 2: Create cloudformation-stack

```bash  
  aws cloudformation create-stack \
    --stack-name gitlab-runner-stack \
    --template-body file://Runner-Cloudformation-template/runner.yml \
    --parameters ParameterKey=GitLabRunnerToken,ParameterValue=<runner authentication token> \
    --region cn-northwest-1 \
  --profile Administrator-Role-<Account-id>

  
```  


### Notes:  

1. Replace `<AccountId>` and `<runner authentication token>` in above command..  
