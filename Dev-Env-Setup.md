[Back to Main Page](https://github.com/interpss/DeepMachineLearning)

[Back to Main Page](https://github.com/interpss/DeepMachineLearning)
* **Python Installation**

The default TensorFlow programming language is Python. You can follow the instructions on the [www.python.org](https://www.python.org/downloads/) page to download Python of **web-based installer** version and install Python by default.

* **PyDev Installation on Eclipse**

Start Eclipse, click Help->Install New Software and click the Add button.

Name fill: **Pydev**, Location fill ：**http://pydev.org/updates**

* **Python Interpreter Configuration**

In the Eclipse menu bar, click Windows ->Preferences.In the dialog box, click pyDev->Interpreter - Python.Click on the New button to select the path of python.exe

* **TensorFlow Installation**

Please follow the instructions on the [Install TensorFlow](https://www.tensorflow.org/install/install_windows) page to install TensorFlow on Windows. Using the Native Pip method (without GPU) is recommended.

```      
pip3 install --upgrade tensorflow
```
* **Py4J Installation**

[Py4J](https://www.py4j.org) is used to bridge the communication between TensorFlow ML engine and InterPSS Power System Model service. Use the following command to install Py4J to your Python env on Windows:

```      
pip3 install --upgrade py4j
```



