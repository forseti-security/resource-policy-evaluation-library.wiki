# Configuring GCP resources

This document will walk you through setting up a Stackdriver Log Export for your entire organization, filtering for AuditLog entries that create or update resources, and sending those log entries to a Pub/Sub topic. We will subscribe to that topic and evaluate each incoming log message and attempt to map it to a resource that *Micromanager* recognizes. If so, we'll evaluate it with micromanager and any configured policy engines.

If you prefer to operate on a specific folder or project, the log export commands in this document should be altered appropriately.

## Prerequisites

This document assumes you have the [Google Cloud SDK](https://cloud.google.com/sdk/) installed, and the _gcloud_ binary in your _PATH_. We also assume that _gcloud_ is authenticated as a user (or serviceAccount) with the appropriate permissions.

We'll need to set some environment variables that will be used in later commands. We need the _Project ID_ of the Google project we'll be deploying cloud resources into. We also need the _Organization ID_ you wish to capture events from (See [Retrieving your Organization ID](https://cloud.google.com/resource-manager/docs/creating-managing-organization#retrieving_your_organization_id)).

```shell
# The project ID of the google project to deploy the cloud resources into
project_id='my-project-id'
organization_id='000000000000' # The numeric ID of the organization 
```

## Setting up the Stackdriver log export

First, we'll configure a log export to send specific logs to a pub/sub topic. In this example, we will export logs from the entire organization so we catch events from each project. We will filter for AuditLog entries where the _methodName_ contains the strings _.create_, _.update_, or _.insert_. You can tweak the export and filter to suit your needs.

```bash
gcloud beta logging sinks create micromanager-events \
  pubsub.googleapis.com/projects/$project_id/topics/micromanager-events
  --organization=$organization_id \
  --include-children \
  --log-filter='protoPayload.methodName: (".create" OR ".update" OR ".insert") protoPayload."@type"="type.googleapis.com/google.cloud.audit.AuditLog"'

```

## Setting up the Pub/Sub resources

We now need to create the Pub/Sub topic and subscription, and add an IAM binding to allow the log export writer to publish to the topic.

```shell
# Creating the topic
gcloud pubsub topics create micromanager-events --project=$project_id

# Get the writer identity for the log export
writer_id=$(gcloud logging sinks describe micromanager-events \
  --project=$project_id \
  --format='value(writerIdentity)'
)

# Add an IAM binding allowing the log writer to publish to our topic
gcloud alpha pubsub topics add-iam-policy-binding micromanager-events \
  --member=$writer_id \
  --role=roles/pubsub.publisher \
  --project=$project_id

# Create the subscription our application will use
gcloud pubsub subscriptions create micromanager \
  --topic micromanager-events \
  --project=$project_id

```
# Running OPA with our policies

We'll be using the [Open Policy Agent](https://www.openpolicyagent.org/) docker image with policies located in a folder named _policy_. You can use your own policies as long as they match the schema used by Micromanager.

```shell
docker run -d \
  -v $(pwd)/policy:/opt/opa/policy \
  -p 8181:8181 \
  openpolicyagent/opa \
  run --server /opt/opa/policy
```

# Writing our application

Now we'll write a python application that listens for Pub/Sub messages, and evaluates policies on resources we recognize. For the sake of simplicity we're using Google's _Application default credentials_, but we're defining them explicitly so its easy to replace with your preferred method of authenticating to Google's services.

```python
```