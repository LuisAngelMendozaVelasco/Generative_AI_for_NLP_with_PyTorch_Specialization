# Reading: **Cost Functions**

Cost functions play a central role in training machine learning models. They measure how well a model's predictions match the actual target values. During training, optimization algorithms such as gradient descent attempt to minimize the cost function by adjusting model parameters. A well-defined cost function allows the learning algorithm to quantify prediction errors and determine how parameters should be updated to improve the model.

In this reading, you will explore the role of cost functions in model training and examine two commonly used regression cost functions, mean squared error (MSE) and mean absolute error (MAE). You will also compare their behavior, especially in the presence of outliers.

## Role of cost functions in model training

A cost function measures the difference between the predicted outputs of a model and the actual target values. It summarizes the total prediction error across the training dataset into a single numeric value.

During model training, the learning algorithm repeatedly evaluates the cost function. The parameters of the model are updated in a way that reduces this cost. For example, in linear regression, the model predicts a value based on input features and learned parameters. The cost function evaluates how far these predictions are from the true values.

The optimization process can be viewed as navigating a loss surface, where the horizontal axes represent model parameters and the vertical axis represents the cost value. Gradient descent moves across this surface toward the lowest point, which corresponds to the best set of parameters. A well-designed cost function is important because it provides meaningful feedback to the learning algorithm and guides parameter updates during training.

## Mean squared error (MSE)

![](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/h-mizbyPDh1A-xMwQu7Dxg/Picture1.jpg)Mean squared error (MSE) is one of the most widely used cost functions for regression problems. MSE calculates the average of the squared differences between predicted values and actual target values. Squaring the errors ensures that larger errors contribute more heavily to the cost.

The mathematical expression for MSE is:

MSE = (1 / n) Σ (y\_pred − y\_true)^2  
Where:

- **n** is the number of training samples
    
- **y\_pred** represents the predicted value
    
- **y\_true** represents the actual value
    

MSE has several important properties:

- It penalizes larger errors more heavily because errors are squared.
    
- It ensures that the cost function is smooth and differentiable.
    
- It works well with gradient-based optimization methods.
    

Because of these properties, MSE is commonly used in linear regression and many other regression-based machine learning models.

## Mean absolute error (MAE)

![](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/Ppi5lqp4-LWd_4vutMr77Q/Picture2.jpg)![](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/89YIO0aglWjM-kNO1scS-w/Picture3.png)Mean absolute error (MAE) is another commonly used cost function for regression tasks.

Instead of squaring prediction errors, MAE calculates the average of the absolute differences between predicted values and actual values.

The formula for MAE is:

MAE = (1 / n) Σ |y\_pred − y\_true|

In this case, the magnitude of the error is considered directly without squaring it.

MAE has the following characteristics:

- All errors contribute proportionally to the cost.
    
- Large errors do not receive disproportionately large penalties.
    
- The loss function is less sensitive to extreme prediction errors.
    

Because MAE treats all errors linearly, it provides a more balanced measure of prediction accuracy when extreme values are present.

## Sensitivity to outliers

A key difference between MSE and MAE is how they respond to outliers, which are unusually large errors in the dataset. Because MSE squares each error term, large errors become significantly larger after squaring. As a result, MSE strongly penalizes outliers and forces the model to adjust parameters to reduce these large errors.

This behavior can be beneficial when large errors are undesirable and must be minimized aggressively. However, it can also cause the model to overreact to a few extreme observations. MAE behaves differently. Since it uses absolute values instead of squared errors, large errors are not amplified as much. This makes MAE more robust to outliers.

For example:

- If a prediction error is **10**, the squared error becomes **100** under MSE.
    
- Under MAE, the error remains **10**.
    

As a result, MAE is often preferred when the dataset contains noisy observations or extreme values.

## Choosing between MSE and MAE

The choice between MSE and MAE depends on the characteristics of the dataset and the goals of the model.

MSE is often preferred when:

- Large errors should be penalized heavily.
    
- Smooth gradients are needed for efficient optimization.
    
- Outliers are relatively rare.
    

MAE is often preferred when:

- The dataset contains many outliers.
    
- Robustness to extreme values is important.
    
- Equal weighting of all errors is desired.
    

In many machine learning workflows, both metrics are evaluated to understand model performance from different perspectives.

## Summary

In this reading, you learned that:

- Cost functions guide model training by measuring the difference between predicted values and actual targets.
    
- Optimization algorithms use these functions to determine how model parameters should be updated.
    
- Mean squared error calculates the average squared difference between predictions and targets, heavily penalizing large errors and providing smooth gradients for optimization.
    
- Mean absolute error calculates the average absolute difference between predictions and targets, treating all errors proportionally and providing greater robustness to outliers.
    
- Understanding the behavior of these cost functions helps practitioners choose appropriate evaluation metrics and design effective training procedures for regression models.
