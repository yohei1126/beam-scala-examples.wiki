# credential

* generate credential using the one of following options
* authorize gcloud to access the Cloud Platform with Google user credentials

```
$ gcloud auth login --brief
```

* provide authentication credentials to your application code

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
  --tempLocation=gs://[your-temporary-bucket] \
  --output=gs://[your-output-bucket]
```