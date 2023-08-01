# Basic model  

```
from tensorflow import keras
from tensorflow.keras import layers, Model
import tensorflow as tf

def reshape_for_timeseries(df):
    return df.to_numpy().reshape(df.shape[0], 1, df.shape[1])


X_train_expanded = reshape_for_timeseries(X_train)

input_shape = (X_train_expanded.shape[1], X_train_expanded.shape[2])
# try adding the batch normalization after
inputs = keras.Input(shape=input_shape)
x = layers.BatchNormalization()(inputs)
x = layers.Dense(40, activation="relu")(x)
x = layers.Dense(4, activation="relu")(x)
x = layers.SimpleRNN(128)(x)
x = layers.Dense(20, activation="relu")(x)
x = layers.Dense(10, activation="relu")(x)
output = layers.Dense(1, activation='sigmoid', name='output')(x)

model = Model(inputs=inputs, outputs=output)

def compile_model(model, initial_learning_rate=1e-3, decay_steps=10000, decay_rate=0.9, patience=2):
    
    lr_schedule = tf.keras.optimizers.schedules.ExponentialDecay(
        initial_learning_rate=initial_learning_rate,
        decay_steps=decay_steps,
        decay_rate=decay_rate)

    model.compile(
        optimizer=tf.keras.optimizers.Adam(learning_rate=lr_schedule),
        loss='binary_crossentropy',
        metrics=['AUC']  # I think if you don't pass this the Random Search fails 
    )

    return model 

model = compile_model(model)

history = model.fit(x=X_train_expanded, 
                    y=y, 
                    epochs=10,
                    # validation_data=(X_test_expanded, y_test), 
                    #callbacks=[callback]
                   )
```

## Basic model (2d) 
```
# quick random X_train with the same dimensions 
X = np.random.rand(100, 50, 10)

# some random targets between 0 and 1
y = np.random.randint(0, 2, (100, 50))

input_shape = X.shape[1], X.shape[2]
output_shape = y.shape[1]

inputs = keras.Input(shape=input_shape)
x = layers.BatchNormalization()(inputs)
x = layers.Dense(20, activation="relu")(x)
x = layers.SimpleRNN(128, input_shape=(935, 20))(x)
x = layers.Dense(20, activation="relu")(x)
output = layers.Dense(output_shape, activation='sigmoid', name='output')(x)

model = Model(inputs=inputs, outputs=output)

model.compile(
    optimizer=tf.keras.optimizers.Adam(learning_rate=1e-3),
    loss='categorical_crossentropy',
)


%%time 

early_stopping_callback = tf.keras.callbacks.EarlyStopping(monitor='loss', patience=2)

LOG_DIR = f"{int(time.time())}"
tensorboard = TensorBoard(log_dir=LOG_DIR)

tuner = RandomSearch(
    make_model,
    objective=keras_tuner.Objective('val_auc', 'max'),

    max_trials=30,  # how many variations on model?
    executions_per_trial=2,  # how many trials per variation? (same model could perform differently)
    directory=LOG_DIR)

tuner.search(x=[X_train_ts, X_train_non_ts],
             y=y_train,
             epochs=10,
             batch_size=128,
             callbacks=[keras.callbacks.TensorBoard("/tmp/tb_logs"), 
                        early_stopping_callback],
             validation_data=([X_test_ts, X_test_non_ts], y_test))

```

## More complex graph model (two inputs which are treated differently) 

```
def make_model(hp, timeseries_part=X_train_ts, non_timeseries_part=X_train_non_ts):
    
    
    # define your hyperparams ahead of time 

    use_dropout_1 = hp.Boolean(name='dropout_bool_1')
    dropout_amount_1 = hp.Float(name='dropout_amount_1', min_value=.05, max_value=.4, step=.05, parent_name='dropout_bool_1', parent_values=True)
    
    use_dropout_2 = hp.Boolean(name='dropout_bool_2')
    dropout_amount_2 = hp.Float(name='dropout_amount_2', min_value=.05, max_value=.4, step=.05, parent_name='dropout_bool_2', parent_values=True)
    
    use_dropout_3 = hp.Boolean(name='dropout_bool_3')
    dropout_amount_3 = hp.Float(name='dropout_amount_3', min_value=.05, max_value=.4, step=.05, parent_name='dropout_bool_3', parent_values=True)
    
    dense_layer_size_1 = hp.Int(name='dense_layer_size_1', min_value=5, max_value=50, step=5)
    
    dense_layer_size_2 = hp.Int(name='dense_layer_size_2', min_value=5, max_value=50, step=5)
        
    dense_layer_size_3 = hp.Int(name='dense_layer_size_3', min_value=5, max_value=50, step=5)
    
    rnn_size_1 = hp.Int(name='rnn_size_1', min_value=6, max_value=256)
    
    
    timeseries_input = keras.Input(shape=(timeseries_part.shape[1], timeseries_part.shape[2]))
    non_timeseries_input = keras.Input(shape=(non_timeseries_part.shape[1]))

    
    ts = layers.BatchNormalization()(timeseries_input)
    ts = layers.Dense(dense_layer_size_1, activation='relu')(ts)
    ts = layers.BatchNormalization()(timeseries_input)
    if use_dropout_1:
        ts = layers.Dropout(dropout_amount_1)(ts)
    ts = layers.SimpleRNN(rnn_size_1)(ts)
    ts = Model(inputs=timeseries_input, outputs=ts)

    nts = layers.BatchNormalization()(non_timeseries_input)
    nts = layers.Dense(dense_layer_size_2, activation='relu')(nts)
    if use_dropout_2:
        nts = layers.Dropout(dropout_amount_2)(nts)
    nts = Model(inputs=non_timeseries_input, outputs=nts)

    combined = tf.keras.layers.Concatenate()([ts.output, nts.output])
    combined = layers.BatchNormalization()(combined)
    if use_dropout_3:
        combined = layers.Dropout(dropout_amount_3)(combined)

    z = layers.Dense(dense_layer_size_3, activation='relu')(combined)

    output = layers.Dense(1, activation='sigmoid', name='output')(z)

    model = Model(inputs=[timeseries_input, non_timeseries_input], outputs=output)
    
    model.build(input_shape=[(timeseries_part.shape[1], timeseries_part.shape[2]), 
                         (non_timeseries_part.shape[1])])
    
    return compile_model(model) 
```

## example with keras_tuner and multiple inputs 
```
from keras_tuner.tuners import RandomSearch
from keras_tuner.engine.hyperparameters import HyperParameters
import keras_tuner
import time
from tensorflow.keras.callbacks import TensorBoard

# checks for convergence and stops training 
early_stopping_callback = tf.keras.callbacks.EarlyStopping(monitor='loss', patience=2)

LOG_DIR = f"{int(time.time())}"
tensorboard = TensorBoard(log_dir=LOG_DIR)

# there are of course other more advanced searches 
tuner = RandomSearch(
    make_model,
    objective=keras_tuner.Objective('val_auc', 'max'),
    max_trials=30,  # how many variations on model?
    executions_per_trial=2,  # how many trials per variation? (same model could perform differently)
    directory=LOG_DIR)

tuner.search(x=[X_train_ts, X_train_non_ts],
             y=y_train,
             epochs=10,
             batch_size=128,
             callbacks=[keras.callbacks.TensorBoard("/tmp/tb_logs"), 
                        early_stopping_callback],
             validation_data=([X_test_ts, X_test_non_ts], y_test))

tuner.save()  # saves pickle of this object to disk! 
```