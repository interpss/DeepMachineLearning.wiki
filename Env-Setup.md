## Linux Installation
([Back to Main Page](https://github.com/interpss/DeepMachineLearning))

Although Google's TensorFlow could be run on different OS environments, we recommend to use a Linux environment to run TensorFlow deep machine learning engine.

* **Set Bash on Ubuntu on Windows**

If you already have a Linux environment installed, skip this step. 

If you are a Windows 10 user, the simplest way to get a Linux env running is to install Bach on Ubuntu on Windows. Please follow the [**Set Bash on Ubuntu on Windows**](https://msdn.microsoft.com/en-us/commandline/wsl/about#) page to do the installation and configuration. 

* **Python Installation**

The default TensorFlow programming language is Python. You can follow the instructions on the [Install TensorFlow](https://www.tensorflow.org/install/install_linux) page to install Python3.  

* **TensorFlow Installation**

Please follow the instructions on the [Install TensorFlow](https://www.tensorflow.org/install/install_linux) page to install TensorFlow. Using the Native Pip method (without GPU only) is recommended.

* **Py4J Installation**

[Py4J](https://www.py4j.org) is used to bridge the communication between TensorFlow ML engine and InterPSS Power System Model service. Use the following command to install Py4J to your Python env on Linux:

```      
      sudo pip install py4j
```

## Development Env Configuration
([Back to Main Page](https://github.com/interpss/DeepMachineLearning))
