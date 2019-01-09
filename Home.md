# authentication

* This sample requires following IAM permissions.
  * `Storage Object Creator`
  * `Dataflow Worker`
* authorize gcloud to access the Cloud Platform with Google user credentials

```
$ gcloud auth login --brief
```

* Or provide authentication credentials to your application code

```
$ export GOOGLE_APPLICATION_CREDENTIALS=/path/to/your-service-account.json
```

# build

```
$ sbt assembly
```

# deploy pipeline to CloudDataflow

```
$ java -jar \
  target/scala-2.12/beam-scala-examples-assembly-1.0-SNAPSHOT.jar \
  --runner=DataflowRunner \
  --project=fr-stg-datalake \
  --tempLocation=gs://[your-temporary-bucket]/temp \
  --output=gs://[your-output-bucket]/outpu
```