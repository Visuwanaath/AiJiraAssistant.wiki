# Language for API framework:
Nodejs w/ Javascript + Express

# Hosting service:
AWS + EC2 for the API

# Model inference service:
AWS Bedrock

Smaller model for pre-parsing potential use:
AWS Bedrock

_Might experiment with sagemaker during testing phase._

# Potential Model architecture:

The initial model for summarizing/parsing information

The primary model for inferring key points and conducting transactions to the API

# Primary Thirdparty API's:
- [Microsoft Graph API](https://learn.microsoft.com/en-us/graph/use-the-api)

- [Jira API](https://developer.atlassian.com/server/jira/platform/rest-apis/)

- [AWS Bedrock - npm](https://www.npmjs.com/package/@aws-sdk/client-bedrock)

# Potential third party dependencies:
- [Graph Client - npm](https://www.npmjs.com/package/@microsoft/microsoft-graph-client)

- [Jira Client - npm](https://www.npmjs.com/package/jira-client)