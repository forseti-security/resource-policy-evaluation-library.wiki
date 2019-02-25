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

Now we need to write a python application that listens for Pub/Sub messages, and evaluates policies on resources we recognize. For the sake of simplicity we're using Google's _Application default credentials_, but we're defining them explicitly so its easy to replace with your preferred method of authenticating to Google's services.

## Translating the Stackdriver logs to a common format

The Stackdriver AuditLogs contain all the data we need, but the format of the log varies between different google products. We need to write a function that translates these log messages to a uniform format that contains only the data needed to find the resource in Google's APIs. This turned out to be easier said than done:

```python
class UnrecognizedResourceTypeError(Exception):
    pass

class ResourceTypeNotFoundError(Exception):
    pass


def log_to_resource(log_message, **kargs):
    ''' Takes a Pub/Sub message and returns a resource if the resource type is
    recognized and supported. Any keyword args will be passed to the resource
    constructor  '''

    map_log_messsge_to_resource_data = {
            "gke_cluster": {
                    "resource_name": "resource.labels.cluster_name",
                    "resource_location": "resource.labels.location",
                    "project_id": "resource.labels.project_id"
            },
            "cloudsql_database": {
                    "resource_name": ["resource.labels.database_id", lambda x: x.split(':')[-1] ],
                    "resource_location": "resource.labels.region",
                    "project_id": "resource.labels.project_id"
            },
            "gcs_bucket": {
                    "resource_name": "resource.labels.bucket_name",
                    "resource_location": "resource.labels.location",
                    "project_id": "resource.labels.project_id"
            },
            "bigquery_dataset": {
                    "resource_name": "resource.labels.dataset_id",
                    "project_id": "resource.labels.project_id"
            },
            "bigquery_resource": {
                    "resource_name": "resource.labels",
                    "project_id": "resource.labels.project_id"
            },
            "gce_instance": {
                    "resource_name": ["protoPayload.resourceName", lambda x: x.split('/')[-1] ],
                    "project_id": "resource.labels.project_id",
                    "resource_location": "resource.labels.zone"
            }
    }

    try:
        m = json.loads(log_message)
    except JSONDecodeError as e:
        # If its not valid JSON, we can't proceed
        raise e

    resource_type = jmespath.search('resource.type', m)
    if resource_type is None:
        raise ResourceTypeNotFoundError()

    def format_data(resource_type, m):
        resource_data = {'resource_type': resource_type}

        if resource_type not in map_log_messsge_to_resource_data:
            raise UnrecognizedResourceTypeError()
        resource_data_map = map_log_messsge_to_resource_data[resource_type]

        for key in resource_data_map:
            path = resource_data_map[key]

            # Sometimes we need to parse a string to get the data we need so we
            # support passing a function to parse the jmespath result before
            # returning it
            if isinstance(path, list):
                path, func = path
                resource_data[key] = func(jmespath.search(path, m))
            else:
                resource_data[key] = jmespath.search(path, m)

        return resource_data

    data = format_data(resource_type, m)

    return Resource.factory('gcp', data, **kargs)
```
