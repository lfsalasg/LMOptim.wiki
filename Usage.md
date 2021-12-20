# The `.input` file
The input file is divided into two sections, a header and a body. The header contains the configuration settings and the body contains the experimental data to fit. You can find a template on the repo. You can add comments by starting the line with th **#** symbol. Block commenting is not possible. Any empty line is ignored. 

## Header of the input file

The header contains the the following settings for the optimization engine (in squared brackets the default value):

* **job-name: _[Optimization]_** You can add a name for the current job.
* **x-set-size:** You have to specify the number size set of the independent variables.
* **init-param:** The initialization parameters for the simulation. 
* **derivative-step: _[0.00002]_** The optimizer uses a centered first order finite difference to compute the derivates. This value corresponds to 2h.
* **damping-factor: _[1]_** This is the Levenberg-Marquardt damping factor. Increase the value if the optimizer seems to be taken too many steps to finish, increase the value of the damping-factor. 
* **max-steps: _[20]_** Maximum number of steps to run the optimizer. If the maximum number of steps is reached, you may want to start with the last parameters saved in the log file. 
* **tolerance: _[0.01]_** The current implementation of the Levenberg-Marquardt stops when the change of the mse from the previous and the current step is smaller than the tolerance. This tolerance does not guarantee that the fitting succesfully represents the input data. 
* **use-cores: _[1]_** For parallel computing (supported on RASPA) you can specify the number of cores to use in parallel. 
* **save-jacobian:** If specified, the optimizer saves the jacobian matrices for each step. Not implemented yet
* **save-xy:** If specified, it will save the estimated values on each step. Not implemented yet
* **save-mse:** If specified, the optimizer saves the MSE for each step. Not implemented yet.
* **save-log:** If specified, the optimizer saves a log. 

## Body of the input file

The engine interprets a line starting by a number as the beginning of the body. You can't and shouldn't specify any property in the body. This section contains the conditions of the observed values and the observed values itself. Each line represents a point to fit and must be in the following order.
* **Column 1 to n:** The conditions of each observed point.
* **Column n+1:** The observed point
* **Column n+2 and above:** You can add here additional information, these places are not currently used but we could use them in further implementations.

Every column is separated by space or tabulation and numbers can be in scientific notation and use dot as decimal separator. Please avoid using comma.

# Structure of the engine

Optimization
```
|
| main.py
| calculus.py
| callables.py
| settings.py
| utilities.py
| interfaces/
|-- RASPA/
|---- launch.py
| tmp/
| workplace/
|-- RASPA/

```


