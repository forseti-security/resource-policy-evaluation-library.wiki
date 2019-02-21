# Configuring GCP resources

## Setting up the Stackdriver log export

Here we'll configure a log export to send specific logs to a pub/sub topic. In this example, we will export logs from the entire organization so we catch events from each project. We will filter for AuditLog entries where the _methodName_ contains the strings _.create_, _.update_, or _.insert_. You can tweak the export and filter to suit your needs.

```bash
gcloud beta logging sinks create micromanager-events \
  pubsub.googleapis.com/projects/<my-project>/topics/micromanager-events
  --organization=<your_org_id> \
  --include-children \
  --log-filter='protoPayload.methodName: (".create" OR ".update" OR ".insert") protoPayload."@type"="type.googleapis.com/google.cloud.audit.AuditLog"'

```

## Setting up the Pub/Sub resources

We now need to create the Pub/Sub topic and subscription, and add an IAM binding to allow the log export writer to publish to the topic.

```shell
# Creating the topic
gcloud pubsub topics create micromanager-events --project=<my-project>

# Get the writer identity for the log export
writer_id=$(gcloud logging sinks describe micromanager-events \
  --project=<my-project-id> \
  --format='value(writerIdentity)'
)

# Add an IAM binding allowing the log writer to publish to our topic
gcloud alpha pubsub topics add-iam-policy-binding micromanager-events \
  --member=$writer_id \
  --role=roles/pubsub.publisher \
  --project=<my-project-id>

# Create the subscription our application will use
gcloud pubsub subscriptions create micromanager \
  --topic micromanager-events \
  --project=<my-project-id>

```

