# Upload your Strategy

---
## Previously...

You have created a strategy by:

* Coding the complete strategy from the [Create](strategy_guides/structure.md) page.

**OR**

* Picking up a ready strategy from the [pyalgostrategypool](https://github.com/vegaalgos/pyalgostrategypool){target=_blank} package.

---
## Now...
You are now ready to upload your strategy into your Algo account for Backtesting, Paper Trading and/or Real Trading. 

---
## Before you start...
* Make sure you have an active working Algo account ready to go!
* Open a Jupyter Notebook.
* If you have coded the strategy yourself and not used a ready strategy from the [pyalgostrategypool](https://github.com/vegaalgos/pyalgostrategypool){target=_blank} package, then make sure your strategy file (.py) and the Jupyter Notebook **are in the same folder**. 

---
## Let's Start...
Run the following code snippets into the Jupyter Notebook one by one (or all together).


---
### Import statements

```python
import inspect
from pyalgotrading.algo import AlgoConnection
```

---
- **Import a ready strategy**
```python
from pyalgostrategypool.strategy_ema_regular_order import StrategyEMARegularOrder
```

- **Import your own strategy**
```python
from strategy_sma_regular_order import StrategySMARegularOrder
```

---
### Establish a connection to the Algo Platform

```python
algo_connection = AlgoConnection()
algo_connection.get_authorization_url()
```
The output of the above step is:

`Please login to this URL with your Algo credentials and get your developer access token: https://app.vegaalgos.com/user/login`

!!! info "Get Developer Key"
    You will need to log in to your Algo account and fetch the access token from:  ([See How](prerequisites.md/#vegaalgos-account){target="_blank"})  
    **Settings** -> **General** -> **Developer Options**  
  
Once you have the access token, set it in the code as shown here:

```python
algo_connection.set_access_token('4365817b795770ea31040a21ad29c8e78b63ad88')
```
Replace the token you have copied with the token in the code above.

---
### Print your Strategy code
You can print your strategy code once to verify if this is the correct code before uploading it to the platform. This step is optional.
```python
print(inspect.getsource(StrategySMARegularOrder))
```

---
### Upload your Strategy
Upload your strategy as shown in the code below.
```python
algo_connection.create_strategy(StrategySMARegularOrder)
```

---
### Re-upload your Strategy after modifications
If you are re-uploading your strategy after some changes, then use the ```overwrite``` switch as shown here.
```python
algo_connection.create_strategy(StrategySMARegularOrder, overwrite=True)
```

---
## What's Next...
You are now ready to test your uploaded strategy and perform Backtesting, Paper Trading and/or Real Trading with it.

---
