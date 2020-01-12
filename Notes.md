# AWSBlogTweeter

## Summary
Application to Tweet out the entries to the AWS Blog using the Twitter handle @AWSBlogUnreal<br>
_'Unofficial' would have exceeded Twitter's max length for a Twitter handle!_

## Next Steps: 11th Nov. 2019 - Changed this process to implement side-by-side versions (email & twitter, new & old)
1. Edit the SAM config file to point at the _dev lambda
1. Build, Deploy, etc. the Local lambda using SAM
1. Run single test sending 5 latest tweets to test Twitter a/c
1. Wait a day or two and re-run with 5 different tweets (not testing the DB checking process)
1. Wait a further day and re-test this time with over-lapping numbers
1. Test setting the published flag to false after entering a twitter handle

## Step-by-step
Every Y minutes:
1. Call to AWS Blog site to get the latest X blog entries.
1. Call to DynamoDB with details from the new blog entries to enquire which have been posted.
1. Retrieve Blog Name and Hashtag, check for new authors and send follow to known twitter handles.
1. Publish Blog Name, Hashtag & URL to Twitter (possibly multiple times)

## Updates due
- Unit tests - Some, need more, need coverage report. Karma?
- Break-up app.js - Do I need to pull out the formation of the HTTP call and use a .json file in Dev mode?
- Can I add the SAM commands to the package.json so they have short forms?
- Simplify logging to not output all of what it returned by twitter [DONE]
- Implement SAM/AWS CloudFormation/Local Lambda - Push to remote [DONE]
- Integrate with VSCode's AWS Plugin [DONE]
- Implement Typescript?
- Automated back-ups of DynamoDB tables [DONE]
- Implement setting 'published' flag to false so a tweet is re-published [DONE]
  - Does this need a new table which holds a hash of published tweets?
  - What are the rules around published tweets?
  - How can we not incrememnt a user's tweet count when just updating their twitter handle with the unpublished flag
- Implement using commas in list of author names in place of A and B and C and D [DONE]
- The error codes coming from Twitter: MUST be emailed to me so I know something's happened.
- should I automatically DM every user who's handle I mention? May get more followers. Could only do so once after using for the 1st time. 

## Bug fixes
- Add email on error & fail
  E.g. Where a Twitter handle has an Err 3. code. 

## What's missing from a proper CI/CD process?
- Implement AWS CodeBuild
- Point it at GitHub repo

## Long-term upgrades to the application
- AWS Elastic Beanstalk/API Gateway/Lambda - Front-end for adding TwitterHandles and Enabling re-sending of a tweet
- AWS Amplify for simple static website
- Implement local DynamoDB - Not sure this is a good idea. Heard bad things.
