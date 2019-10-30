# AWSBlogTweeter

## Summary
Application to Tweet out the entries to the AWS Blog using the Twitter handle @AWSBlogUnreal<br>
_'Unofficial' would have exceeded Twitter's max length for a Twitter handle!_

## Step-by-step
Every Y minutes:
1. Call to AWS Blog site to get the latest X blog entries.
1. Call to DynamoDB with details from the new blog entries to enquire which have been posted.
1. Retrieve Blog Name and Hashtag, check for new authors and send follow to known twitter handles.
1. Publish Blog Name, Hashtag & URL to Twitter (possibly multiple times)

## Updates due
- Unit tests
- Break-up app.js
- Simplify logging to not output all of what it returned by twitter
- Implement SAM/AWS CloudFormation/Local Lambda - Push to remote
- Implement local DynamoDB
- Integrate with VSCode's AWS Plugin
- Implement Typescript?
- Automated back-ups of DynamoDB tables [IN_PROGRESS]
- Implement setting 'published' flag to false so a tweet is re-published [DONE]
- Implement using commas in list of author names in place of A and B and C and D

## What's missing from a proper CI/CD process?
- Implement AWS CodeBuild
- Point it at GitHub repo

## Long-term upgrades to the application
- AWS Elastic Beanstalk/API Gateway/Lambda - Front-end for adding TwitterHandles and Enabling re-sending of a tweet