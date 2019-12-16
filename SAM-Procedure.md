1. Start docker for the build to use

1. Delete previous build (PowerShell terminal in VSCode):

   `del .\.aws-sam\ -R`

1. Build

   `sam build --use-container`

   Or (including a non-default location for the template):

   `sam build --use-container --template config\template.yml`

1. Had upper-case the params in the file to match the env vars in the code
   Note: `-d [port]` is needed for connecting to the debugger only

   `sam local invoke tweetOutBlogPosts -d 5677 --no-event --env-vars dev.json`

   Or using config folder to tidy things up:
   Note: to change the location of template.yml you have to change how it refers to where the code-base is in its `codebase` element.

   `sam local invoke tweetOutBlogPosts -d 5678 --no-event --env-vars config/dev.json --template config/template.yml`

   Note: changes to `template.yml` and other files need a delete & build before they are in play.

1. How to over-ride cached layers either at the command-line during `invoke` or in the `template.yml` file in the layer's section?

1. How to run sam deploy but not deploy tests OR node_modules (taken care of by node_modules layer). Also create script for when you want to deploy the node_modules layer (simply a separate template.yml?)

1. Then using the Debugger in VSCode select 'Run'

   Once you've run a few times and debugged all the issues and fixed them...

1. Had to comment-out the nodejs.jar section of the template file 1st. Not sure what to do there???

   `sam package --template-file config/template.yml --s3-bucket awsblogtweeter --output-template-file packaged.yaml`

1. This command is given to you by the output of the previous command (Once you get the IAM Role created correctly):

1. Be sure that your function in your template file has a name you don't use already! Then:

   `sam deploy --template-file C:\...\AWSBlogTweeter\packaged.yaml --stack-name aws-blog-tweeter --capabilities CAPABILITY_IAM`