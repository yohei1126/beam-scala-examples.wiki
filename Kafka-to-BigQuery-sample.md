# authentication

* This sample requires following IAM permissions.
  * `Storage Object Creator`
  * `Dataflow Worker`
  * `Viewer`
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
  target/scala-2.12/beam-scala-examples-assembly-1.0-SNAPSHOT.jar  \
  --runner=DataflowRunner \
  --project=your-project \
  --tempLocation=gs://your-bucket/temp/ \
  --bootstreapServers=host:port \
  --destTable=project:dataset.table \
  --streaming=true
```