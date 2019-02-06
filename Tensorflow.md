- [Overview and low level TF](#overview-and-low-level-tf)
  * [What is tensorflow?](#what-is-tensorflow-)
    + [API hierarchy](#api-hierarchy)
  * [Programming in Tensorflow](#programming-in-tensorflow)
    + [tf.eager](#tfeager)
    + [Visualising a graph](#visualising-a-graph)
    + [Tensors and Variables](#tensors-and-variables)
        * [Tensor](#tensor)
        * [Variable](#variable)
    + [Debugging tensorflow](#debugging-tensorflow)
      - [Approach to most common error messages](#approach-to-most-common-error-messages)
      - [Shape problems](#shape-problems)
      - [Datatype errors](#datatype-errors)
      - [Debugging full programs](#debugging-full-programs)
- [Machine Learning with TF](#machine-learning-with-tf)
  * [TF.estimator](#tfestimator)
  * [Using tf.estimator end to end](#using-tfestimator-end-to-end)
  * [Dataset API](#dataset-api)
      - [Steps, Max_Steps and Epochs](#steps--max-steps-and-epochs)
  * [Distributed training](#distributed-training)
      - [Note on shuffling](#note-on-shuffling)
    + [Using tensorboard](#using-tensorboard)
    + [Deploy - serving input functions](#deploy---serving-input-functions)
  * [Note on flow](#note-on-flow)
  * [Training on cloud](#training-on-cloud)


# Overview and low level TF 
## What is tensorflow?

- Numerical computation platform that uses directed acyclic graphs (DAG)  
    - Not just ML  

- Tensor: n dimensional array of data 

- Why directed acyclic graphs? 
    - Portability! 
    - Language independent representation of the code 
    - Things get written in python, but run differently depending on the platform and OS  
    - That's why we can run predictions on an offline chip or phone. 
    - This model may be updated locally on a phone (weight update on small devices) 
    - Event allows for federated learning (aggregating multiple users updates)
 
### API hierarchy 
You will probably live in the top two layers (and maybe Keras has made this chart obsolete) 
![](https://i.pinimg.com/originals/2b/a8/bf/2ba8bfd9ba021bdc1c083146db6350e0.png)

- Cloud Machine Learning Engine is hosted Tensorflow. 

## Programming in Tensorflow 
By default, tf uses lazy evaluation (to make the switch from Python to c++ easier)

First you build the DAG 
```
a = ft.constant([5, 3, 8])
b = tf.constant([3, -1, 2])
c = tf.add(a, b)
```
Then you run it 
```
with tf.Session() as sess:  # this ensures the session is closed when we are done 
    result = sess.run(c)
```

Notice how to feed data with the placeholders: 
```
def simple_function(a, b):
  return a+b

z = tf.placeholder('int64', None)
x = tf.placeholder('int64', None)

my_result = simple_function(z, x)

with tf.Session() as sess:
  print(sess.run(my_result, # <--- Can't be a function, or crazy errors happen
                 feed_dict={z: 1, x:3})  # <-- this defines the input features 
       )
```

`z.eval()` is a shortcut, and is used instead of `sess.run()`

For the most frequent operations you can just use (for instance) `a + b` instead of tf.add(a, b)

### tf.eager 

You can also run in `tf.eager`, with eager mode. This executes operations imperatively. This can be useful for development, but not for production. 

To switch modes, run `tfe.enable_eager_execution()

Note: it may make more sense to work in eager, and then switch it off when you want to go to production.

The following is an example using tf.eager. Notice how we don't need to chose the session or run it explicitly.
```
def compute_area(sides):
  a = sides[:, 0]
  b = sides[:, 1]
  c = sides[:, 2]

  s = (a + b + c) / 2
  list_of_areas = tf.sqrt(s * (s-a) * (s-b) * (s-c))

  return list_of_areas

before = tf.constant([
      [5.0, 3.0, 7.1],
      [2.3, 4.1, 4.8]
    ])
print(compute_area(before))

```

### Visualising a graph 

Create the output graph with (example) 
```
with tf.Session() as sess:
    with tf.summary.FileWriter('summaries', sess.graph) as writer:
        a1, a3 = sess.run([z1, z3])
```
- You can then visualise this graph with Tensorboard (optionally you can put it on Google Cloud storage) 
- Can be launched from 
    - datalab 
    - cloudshell 

### Tensors and Variables 

##### Tensor
You can create tensors by stacking constants, for instance 
```
x1 = tf.constant([2, 3, 4])
x2 = tf.stack([x1, x1])
x3 = tf.stack([x2, x2, x2,x2])
```

You can also slice tensors to get "sub-tensors": 
```
x = tf.constant([[3, 5, 7], 
                  4, 6, 8])
y = x[:, 1]
```

##### Variable
- Variables can change value during the computation 
  - They are created with the `get_variable` within a `variable scope`
  - They are generally initialised with a truncated `normal_normal_initialiser`, and `trainable=True` (some exceptions to trainable=True, such as transfer learning) 
- They are initialised with `global_variables_initialiser().run()`

![](https://i.imgur.com/CwmLDNt.png)

- Placeholders are the equivalent of inputs to functions, to avoid hardcoding amounts. 
```
a = tf.placeholder('float', None)
# ... some other steps, and then eventually:
with tf.Session() as session:
    session.run(b, feed_dict={a: [1, 2, 3]})
```

### Debugging tensorflow

#### Approach to most common error messages 
- Try to isolate the method in question 
- Try to fake the input data by hard-coding some input in another interpreter 
- add a bunch of print statements 

#### Shape problems 
- Batches often send incomplete data in the last batch, leading to shape sizes, which no longer match the batch size. That's when you get something like `(?, 3)`

- Shape coercing is done with `tf.reshape`, `tf.expand_dims`, `tf.slice`, `tf.squeeze`

> `reshape()` is the only one you actually need, `expand_dims` and `squeeze` are just cases of these.  
> `tf.expand_dims(n)` --> changes the dimentions of the tensor to n
> `tf.squeeze()` --> removes dimensions 
> `tf.slice(x, start_position, [dim1, dim2, ...])` --> long form way of slicing 

#### Datatype errors 
- You can't add floating point arrays to integer arrays. It doesn't "know" if you want to round to inter, or turn everything into float. 
- to solve this, you use `tf.cast`

#### Debugging full programs 

- Sometimes errors just happen under certain circumstances (e.g. at a particular batch)

Tools: 
- `tf.print`
  - Can be used to log specific tensor values. 
- Prints the actual value, avoiding the lazy execution issue
- Example: 
```
print_ab = tf.Print(s, [a,b])
s = tf.where(tf.is_nan(s), print_ab, s)
```

> - `tfdbg` --> debug! 
> - tensorboard --> also very useful for debugging

Changing the log verbosity can sometimes help with debugging 
- `tf.logging.set_verbosity(tf.logging.INFO)`

# Machine Learning with TF 

## TF.estimator 

Pre-made estimators all have the same API. It actually looks a bit like scikit: 
￼![](https://i.imgur.com/PWYmNou.png)

Feature column API packs data into the input vector. In this case the categorical will be one-hot-encoded. 
feature_column has lots of options

The predict method returns a generator, to loop over predictions 

## Using tf.estimator end to end 

Here will with create a program end to end, with some naive assumptions. 

Getting the data from a single pandas dataframe: 
```
def make_input_fn(df, num_epochs, label):
    return tf.estimator.inputs.pandas_input_fn(
        x=df,
        y=df[label],
        batch_size=128,
        num_epochs=num_epochs,
        shuffle=True,
        queue_capacity=1000,  # shuffle buffer size
        num_threads=1,
    )
```
Creating the feature columns 
```
def make_feature_cols(features):
    # assuming in this case we want everything numeric
    input_cols = [tf.feature_column.numeric_column(k) for k in features]
    return input_cols
```
Clearing the checkpoints (or the model will warm start from the last step) 
```
def clear_checkpoints(path):
    # given that we have checkpoints, we should be able to clear them easily
    shutil.rmtree(path, ignore_errors=True)
```
Creating the actual model: 
```
model = tf.estimator.LinearRegressor(feature_columns=make_feature_cols('my_features'),
                                     model_dir='my_path')
```
Training
```
model.train(input_fn=make_input_fn(df_train,
                                   num_epochs=10,
                                   label='my_label'))
```

Evaluating
```
def print_rmse(model, df):
    metrics = model.evaluate(input_fn=make_input_fn(make_input_fn(df,
                                                                  num_epochs=1,
                                                                  label='my_label')))
    print(np.sqrt(metrics['average_loss']))
```

Making predictions. Notice how it looks as if we are instantiating again, but are actually loading it from disk.

```
import itertools
model = tf.estimator.LinearRegressor(feature_columns = make_feature_cols('my_features'),
                                     path='my_path')

preds_iter = model.predict(input_fn = make_input_fn(df_valid, 1))

preds = [pred['predictions'][0] for pred in list(itertools.islice(preds_iter, 5))]
# wow that was ugly
```
More complex model (DNN)
```
# Now for a DNN
clear_checkpoints('my_path') # <-- important!
model = tf.estimator.DNNRegressor(hidden_units = [32, 8 ,2],
                                  feature_columns = make_feature_cols(features),
                                  model_dir = 'my_path' # actually I should put it somewhere different
                                  )
model.train(input_fn = make_input_fn(df_train,
                                     num_epochs=100))

print_rmse(model, df_valid)
```

## Dataset API 

Used to feed data (which may not fit in memory) to the classifier for training. Let's say that you have the dataset sharded into csvs for instance. 

There are a number of Dataset classes: 
- `df.data.Dataset`
  - `.TextLineDataset` # you will use this one for csvs 
  - `.TFRecordDataset`
  - `.FixedLengthRecordDataset`  

These will be passed as `input_fn` for `tf.estimator.Estimator`
You can also create other generators. 

Let's go through a flow where we read some sharded csvs 
_(note: their code style isn't great, so some things may be adapted)_ 

```
def decode_line(row):
    # careful: cols here isn't a list of names, it is the actual data
    cols = tf.decode_csv(row,
                         record_defaults=[[0],
                                          ['house'],
                                          [0]])
    # record_defaults: not sure about this yet. 
    # seems to be one example of type from the first row, but hard to tell

    features = {'sq_footage': cols[0],
                'type': cols[1]}

    label = cols[2]

    return features, label
```

if only 1 csv:
```
dataset = tf.data.TextLineDataset('train_1.csv').map(decode_line)
```
if multiple csv files
```
dataset = tf.data.Dataset\
    .list_files('train.csv-*')\
    .flat_map(tf.data.TextLineDataset)\
    .map(decode_line)
```
_(note: the -* will match the format , and get all the csv files)_

In either case, it is good practice to shuffle your files: 
```
dataset = dataset.shuffle(1000).repeat(15).batch(128)
# shuffle --> size of the shuffle buffer
# repeat  --> number of epochs
# batch   --> batch size
```

Defining the input function (more on this again later) 
```
def input_fn():  # no input, dataset seems to be global

    # this is a bit of black magic, but seems to always be this way
    # relevant for the deferred execution
    features, label = dataset.make_one_shot_iterator().get.next()

    # always this way, these are tf.nodes, not datasets
    return features, label
```
We can now use this input function to train a model 
```
model.train(input_fn)
```

Interesting note: you can also do preprocessing. Here is an example.
_note: not sure what this example actually does_
```
dataset = tf.data.TextLineDataset(filename)\
    .skip(num_header_lines)\
    .map(add_key)\
    .map(decode_csv)\
    .map(lambda f, l: preproc(f), l)\
    .filter(is_valid)\
    .cache()
```

Structuring the inputs: 
```
def train_input_fn():
    features = {"sq_footage": [100, 200, 300, 100, 200, 300],
        "type": ['house', 'house', 'apt', 'apt', 'apt']}

    labels = [500, 1000, 15000, 800, 1300, 1900]

    return features, labels 
```
_(note: here each batch has the entire dataset)_

 Providing data for predicting: 
```
def predict_input_fn():
    features = {"sq_footage": [1500, 1800],
                "type": ["House", "apt"]}

    return features 
```

When you instantiate, it’s pretty scikitty   
`model = tf.estimator.DNNRegressor(featcols, hidden_units=[3,2])`

Hyperparameters are supposed to have decent defaults, but can naturally be tuned (more on this later) 


Checkpointing 

You will want to check how your model is doing every once in a while. 
You specify the folder for saving: 
```
model = tf.estimator.LinearRegressor(featcols, './model_trained')
model.train(train_input_fn, steps=100)
```

If you don’t delete the checkpoints directory, it will always start from there (which can cause some bugs, btw) 

Native support for pandas example: 

```
def pandas_train_input_fn(df, target):
    features = df.columns.pop(target)
    train_input = tf.estimator.inputs.pandas_input_fn(
        x=df[features],
        y=df[target],
        batch_size=128,
        num_epochs=10,
        shuffle=True,
        queue_capacity=1000
    )
    return train_input

```

#### Steps, Max_Steps and Epochs 
When doing `model.train`, you can define the number of steps, or the max number of step (the later will be useful for warm starts). The epochs the number of times you use the entire data. If you define all 3 parameters I believe this will become over defined. 
 

## Distributed training 
The MLEngine handles distribution  
We work with config files, then `tf.estimator.train_and_evaluate` will take care of things.

Steps: 
- Chose estimator 
- provide run config
- provide train and eval data

Example of `run_config`:

```
run_config = tf.estimator.RunConfig(
    model_dir = output_dir,
    save_summary_steps = 100,
    save_checkpoints_steps = 2000) 
```
Train spec tells the estimator how to get training data (use Dataset API) 
```
train_spec = tf.estimator.TranSpec(input_fn=train_input_fn, max_steps=50000)
```
Note: this can also use a lambda function, if train_input_fn takes params. Observe the following example:

```
train_spec = tf.estimator.TrainSpec(
    input_fn=lambda: read_dataset('./taxi-train.csv',
                                  mode=tf.estimator.ModeKeys.TRAIN),
    max_steps=num_train_steps
)
```

Eval spec controls evaluation
```
eval_spec = tf.estimator.EvalSpec(
    input_fn=evan_input_fn,
    steps=100,  # evals every 100 batches (actually uses separate server)
    throttle_secs = 600,  # but at least once every 10 minutes
    exports = ...  # not covered here yet 
)
```

The estimator will now use what we've defined above:
```
estimator = tf.estimator.LinearRegressor(config=run_config, train_spec, eval_spec)
```

#### Note on shuffling
With distributed training it is very important to use shuffle from the dataset api, it's not enough to have pre-shuffled. 

Also, you can actually shuffle the file names (so that servers don't get fed sequential file names): 

Example of proper shuffling: 
```
dataset = tf.data.Dataset.list_files("train.csv-*") \
    .shuffle(100) \
    .flat_map(tf.data.TextLineDataset) \
    .map(decode_csv)

dataset = dataset.shuffle(1000) \
    .repeat(15) \
    .batch(128)
```

### Using tensorboard 

Fraction of zero values: if you are using a DNN with RELU, then the fraction of zeros is relevant. If all are producing zeros, the NN is dead. 

If you are making a custom estimator, you can fully customise what to monitor by using `tf.summary` (not going there now) 

Observing histograms can help spot needs such as regularization, etc. 

For images and sounds you can "see" and "hear" what is going on, which is freaking awesome. 


### Deploy - serving input functions  
What we want is to have a live, auto-scaled REST API, waiting to receive JSON traffic. 
We will therefore have to make an input function that accepts JSON. 

This will be the `serving_input_function` (as opposed to the old `training_input_function`.

The serving input function will actually only run once, and create the graph (not with every json that arrives). It is therefore important to create it using tensorflow commands. 

```
def serving_input_fn():
    json = {
        'sq_footage': tf.placeholder(tf.int32,
                                     [None]  # <-- this is the batch size
                                     ),
        'prop_type': tf.placeholder(tf.string,
                                    [None])
    }

    # now you'd do your transformations to your heart's content

    features = {
        'sq_footage': json['sq_footage'],
        'type': json['prop_type'],
    }

    return tf.estimator.export.ServingInputReceiver(features, json)
```

Defining the exporter. Latest is the simpler version.   
`exp = tf.estimator.LatestExporter('pricing', serving_input_fn)`

Now everything gets added to the eval epec  
`eval_sepc = tf.estimator.EvalSpec(exporters=exp, ...)`

This will now create a numbered folder, which is the model. It has a saved_model.pb inside.

To send requests to this, you can use the following command line command:   
`gcloud ml-engine predict --model <model_name> --json-instances data.json`

An example request would be 
```
{"instances": [
    {"sq_footage": 1520, "prop_type": "apt"}, 
    {"sq_footage": 1520, "prop_type": "house"}
]}
```
To get predictions directly from a model stored on disk (without deploying):   
`gcloud ml-engine local predict --model-dir <path to containing folder> --json-instances test_jsons.txt`, where the test_jsons.txt is a list of json objects in a file, one object per line. 

Optional: more advanced example, where we are working on images, but want to send them over the web compressed: 
```
def serving_input_fn():
    json = {'jpeg_bytes': tf.placeholder(tf.string, [None])}

    def decode(jpeg):
        pixels = tf.image.decode_jpeg(jpeg, channels=3)
        return pixels

    pics = tf.map_fn(decode, json['jpeg_bytes'], dtype=tf.uint8)
    features = {'pics': pics}
    return tf.estimator.export.ServingInputReceiver(features, json)
```

The json would be 
`{"jpeg_bytes": {"b64"}}`


## Note on flow 
The steps are: 
1. define your decode_csv function 
1. define your read_csv function, that will have a `mode` argument to define train or test (note: this mode is not a string, it is a tf thing) 
1. create features from input data (define types, etc)
1. write the serving input function (makes placeholders for json, etc)
1. define the train_spec and the eval_spec
1. define your estimator 
1. define estimator.train_and_evaluate (note: their nomenclature is terrible, this is also a method of the estimator) 
1. setup monitoring with tensorboard 
1. run training 
1. shut down tensorboard (wow really...) 


# ML in the cloud 

Steps: 
1. Use tf to create the graph and training application 
1. package the trainer application 
1. configure and start a cloudML engine job 

Logic is generally broken into: 
1. task.py file - entry point that knows job level details (ops stuff) 
1. model.py file - actual ML part 

Example of a `model.py`:
```
def train_and_evalutate(args): 
    estimator = tf.estimator.DNNRegressor(
        model_dir=args['output_dir'],
        feature_columns = args['feature_columns'],
        hidden_units=args['hidden_units']
    train_spec = tf.estimator.TrainSpec(
        input_fn=read_dataset(
            args['train_data_paths'], 
            batch_size=args['train_batch_size'], 
            mode=tf.contrib.learn.ModeKeys.Train
        ), 
        max_steps=args['train_steps'])
    exporter = tf.estimator.LatestExporter('exporter', serving_input_fn)
    eval_spec = tf.estimator.EvalSpec(...)
    tf.estimator.train_and_evaluate(estimator, train_spec, eval_spec)
```
Example of a `task.py`
```
parser.add_argument('--train_data_paths', required=True)
parser.add_arguemnt('--train_steps', ...)

```

### Packaging for deployment 
Packaging follows quite strict rules. This is an example for taxifare 
```
taxifare/
taxifare/PKG-INFO
taxifare/setup.cfg
taxifare/setup.py
taxifare/trainer/
taxifare/trainer/__init__.py
taxifare/trainer/task.py
taxifare/trainer/model.py 
```

### Testing that things work: 
To test that this worked, use the following black magic: 
```
export PYTHONPATH=${PYTHONPATH}: /somedir/taxifare

python -m trainer.task \
          --train_data_paths = /somedir/datasets/*train* \
          --train_data_paths = /somedir/datasets/*valid* \
          --train_data_paths = /somedir/output \
          --train_steps=100 --job-dir=/tmp
```

More black magic for testing we have everything right: 

```
gcloud ml-engine local train \
    --module-name=trainer.task \
    --package-path=/somedir/taxifare/trainer \
    -- \
    -- train_datapaths etc.
    REST as before
```

#### Actually running it: 
```
gcloud ml-engine jobs submit training $JOBNAME \
    --region=$REGION \
    --module-name=trainer.task \
    --job-dir=$OUTDIR --staging-bucket=gs://$BUCKET \
    --scale-tier=BASIC \ 
    REST as before 
```

### Scale tiers: 
Basic —> 1 machine 
Standard —> cluster 
basic_GPU —> GPUs 
basic_TPU —> TPU

Caveat: When training, avoid multi-region, which is better for web serving 

### Deploying for predictions 

You get two endpoints: one fast one, and another for batch predictions. 

Example of how setup a CMLE model resource, with a version: 
```
MODEL_NAME="taxifare"
MODEL_VERSION="v1"   # <--- this allows you to switch models easily 
MODEL_LOCATION="gs://${BUCKET}/taxifare/smallinput/taxi_trained/export/Servo/.../"

gcloud ml-engine models create ${MODEL_NAME} --regions $REGION
gcloud ml-engine versions create ${MODEL_VERSION} --model ${MODEL_NAME} --origin
${MODEL_LOCATION} --runtime-version 1.4
```

Once running, it is serverless, and can be called in a way such as this: 

```
credentials = GoogleCredentials.get_application_default()
api = discovery.build("m1", "v1", credentials=credentials)
request_data = [
    {"pickup_longitude": -73.3,
     "pickup_latitude": 40.2,
     "dropoff_longitude": -73.3,
     "dropoff_latitude": 40.1,
     "passenger_count": 2}
]

parent = "projects/%s/models/%s/versions/%s" % ("cloud-training-demos", "taxifare", "v1")

response = api.projects().predict(body={"instances": request_data}, 
                                  name=parent).execute()
```