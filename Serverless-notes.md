https://read.iopipe.com/the-right-way-to-do-serverless-in-python-e99535574454

Node and NPM:

https://www.dyclassroom.com/howto-mac/how-to-install-nodejs-and-npm-on-mac-using-homebrew

```bash
brew install node
npm install -g serverless
serverless create -n pmip-predict -t aws-python3
# This blew away my .gitignore, so I had to manually re-add all the entries I had before.
serverless deploy --region $(aws configure get region)
serverless invoke --region $(aws configure get region) -f hello
```

```bash
# Local testing
serverless invoke local -f hello
serverless invoke local -f predict --data '{"comments":["Check it out this free stuff!!!","I take issue with your characterization."]}'
```

```bash
# First prod predictions
serverless deploy --region $(aws configure get region)
serverless invoke --region $(aws configure get region) -f predict --data '{"comments":["Check it out this free stuff!!!","I take issue with your characterization."]}'
# An error occurred (AccessDenied) when calling the ListObjectsV2 operation: Access Denied
# Go to IAM, click on pmip-predict-dev-us-west-1-lambdaRole, click "Attach policies", check box "AmazonS3FullAccess", click "Attach policy"
# Now get "errorMessage": "Unable to import module 'handler'"
# Look at the logs with
serverless logs --region $(aws configure get region) -f predict
```

```bash
# Solution is to continue the tutorial
serverless plugin install -n serverless-python-requirements
# Add plugins and custom entries to serverless.yml
echo "requests" >> requirements.txt
serverless deploy --region $(aws configure get region)
```

```bash
# Now getting a size limit exceeded problem!
# An error occurred: HealthcheckLambdaFunction - Unzipped size must be smaller than 262144000 bytes (Service: AWSLambdaInternal; Status Code: 400; Error Code: InvalidParameterValueException; Request ID: 4ab8de80-1776-11e9-8f7a-39b89430d770).
# https://github.com/UnitedIncome/serverless-python-requirements#dealing-with-lambdas-size-limitations
# THAT SOLVED IT. Zipped package was 101.54 MB, is now 54.21 MB
```

https://lrgbpftjy3.execute-api.us-west-1.amazonaws.com/dev/predict

```bash
curl -X POST -d '{"comments":["Check it out this free stuff!!!","I take issue with your characterization."]}' https://lrgbpftjy3.execute-api.us-west-1.amazonaws.com/dev/predict?flavor=class
```




