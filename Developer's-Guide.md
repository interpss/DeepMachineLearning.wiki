## NN Model Persistance
It is more convinient to train NN models using Python. However, it is more efficient to run NN models using Java. The following is such an example: 

* Train and save NN Model Save NN Model sample [save_model.py](https://github.com/interpss/DeepMachineLearning/blob/master/ipss.dml/py/c_graph/single_net/save_model.py)

  * Step-1: Start AclfPyGateway - the Model Generation service 
  * Step-2: Run save_model.py to create the NN model. The NN model is saved as ./model/saved_model.pb

* Load the saved NN Model sample [ModelPredictTest.java](https://github.com/interpss/DeepMachineLearning/blob/master/ipss.dml/src/test/predict/ModelPredictTest.java)

   * Make sure that the classpath is properly set 
```
	<classpathentry kind="lib" path="lib/libtensorflow-1.11.0.jar"/>
	<classpathentry kind="lib" path="lib/libtensorflow_jni-1.11.0.jar"/>
```
