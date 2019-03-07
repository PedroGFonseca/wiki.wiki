
# Preprocessing and feature creation

Layers API examples
- `tf.feature_column.categorical_column_with_vocabulary_list`
- `tf.feature_column.bucketized_column`

Technologies for preprocessing
- BigQuery
- Apache Beam
- Tensorflow

It is good practice to place your engineering in a `add_engineered` function, which is used in the input_fn() function. This is used at training and serving. 

Why Beam?
- It's great for time-windowed data
- the same code can be used in training and serving 
    - However you loose access to the helper methods from TF 


Preprocessing can be done in…
- Beam or BigQuery 
    - Remove examples you don’t want to train on 
    - Compute vocabularies for categorical columns 
    - Compute aggregate statistics for numeric columns 
- Beam only 
    - Compute time-windowed statistics for used as input features 
- In TensorFlow or Beam
    - Scaling, discretising, etc of numeric features
    - Splitting, lower-casing etc of textual features 
    - resizing of input images 
    - normalising volume level of input audio

## Cloud Dataflow 
- Creates pipelines between inputs (e.g. bigQuery) and outputs (e.g. Google Cloud Storage) 
- Server-less, and scales elastically (no devops!) 
    - Parallelism and auto-scale 
- Code is written in Apache Beam 
    - is it’s own thing 

Example of a Beam pipeline: 
```
p = beam.Pipeline()

def Transform(line):
    return (count_words(line), 1)

def Filter(key, values):
    return key > 10

(p
    | beam.io.ReadFromText('gs://...')
    | beam.Map(Transform)
    | beam.GroupByKey()
    | beam.FlatMap(Filter)
    | beam.io.WriteToText('gs://...')
 )

p.run();   # only runs when you use this 
```

The same pipeline can work both in Batch and Stream (hence the name Beam) 
- Example of Batch: google cloud storage 
- Example of Stream: google pub/sub

There are *connectors* to get data in different formats, for instance 
- `beam.io.ReadStringsFromPUbSub`
- `beam.io.WriteToBigQuery` 


Terminology: 
Each step is called a transform 
Each transform works on a data structure called Pcollection 
Input: Source 
Output: Sink 
Runners: application specific (e.g. to run locally, on spark, etc) 

Python syntax to make a pipeline: 

```
import apache_beam as beam 

if __name__ == '__main__':
    # create a pipeline parametrized by commandline flags 
    p = beam.Pipeline(argv=sys.argv)
    
    (p
        | 'Read' >> beam.io.REadFromText('gs://...') # read input (in this case from google cloud storage)
        | 'CountWords' >> beam.FlatMap(lambda line: count_words(line))
        | 'Write' >> beam.io.WriteToText('gs://...') # write output (in this case from google cloud storage)
    )

    p.run()
```

## Pcollections
Pcollections are data structures that don’t store data in memory, just pointers to the location of data in the cluster.

Examples of reading data in:
```
# example of reading from a file system
lines = beam.io.ReadFromText('gs://.../input-*.csv.gz')

# example of reading from BigQuery (returns a TableRow, which is in turn passed to a pipeline in a Pcollection)
my_query = "SELECT x, y, z from [project:dataset.tablename]"
rows = beam.io.Read(beam.io.BigQuerySource(query=my_query, project='PROJECT'))
```

When writing to a filesystem, remember that multiple servers may be writing at the same time. To avoid these problems, it defaults to sharding the output. You can prevent the sharding on very small datasets without much risk. 

Example of output: 
`beam.io.WriteToText(file_path_prefix='/data/output', file_name_suffix='.txt’)


## Executing pipelines 

Locally: 
`python ./grep.py`

On the cloud: 
```
python ./grep.py / 
    --project=$PROJECT \
    --job_name=myjob \
    --staging_location=gs=$BUCKET/staging/ \
    --temp_location=gs://$BUCKET/staging/ \
    --runner=DataflowRunner
```