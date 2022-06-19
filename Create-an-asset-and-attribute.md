This wiki page provides instructions for the creation of an asset and attribute. This guide prepares the Open Remote instance for usage with the Time Series Forecasting project.

# Creating an Asset

1. Go to the `Assets` page within the Open Remote manager
2. Add a `Thing Asset` (naming not important)
3. Select the asset and save the `Asset ID` located in the address bar (e.g. http://localhost:9000/manager/#/assets/false/ `3xuDsmzeNPGi9X9d1mM8Zu`)

# Creating an Attribute

1. `Modify` the created Asset
2. Add an `Attribute` with the following specs:
> Custom attribute <br>
> Name: `power` <br>
> Value type: `Number` <br>
3. Add the `Has predicted data points` and `Store data points` configuration items
4. Save the Attribute

The attribute should look like this:
![Attribute Screen Shot](https://github.com/StephenFierce/TimeSeriesForecasting/blob/master/blob/Attribute.png)
