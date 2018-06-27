Brief description of Blackbox and Bayesian optimization

1. Basic usage

Blackbox is designed to be a black box which optimizes computationally expensive and derivative free functions. In our case, that function is the Chi-Square landscape for a particular galaxy. Each model may take several hours to run and returns the Chi-Square at a particular point the parameter space. Given a list of parameter values and the measured function values at those points, Blackbox tells us where we should evaluate the function next to iteratively minimize the function.

There are three basic Blackbox commands:

- **init** gives us an initial set of points when we have no knowledge of the function which we are minimizing. Init will provide a set of points which have a Latin Hypercube distribution such that each point is maximally far from one another. 

- **next** gives us a list of points which we should sample next given a list of parameters and the funciton evaluated at those parameters.

- **analyze** marginalizes the data for visualization of the various covariances of pairs of parameters, the Chi-Square landscape projected along a particular parameter, and measurement of the best-fit values.

In principle you should be able to run Blackbox without any fine-tuning, as its entire purpose is to internally handle that fine-tuning. As a result, the commands to use Blackbox are quite simple:

Some examples:

- To generate an initial sample of 10 points on a 2D grid, with bounds (2.0, 8.0) along the first parameter and (57., 80.) along the second:

```blackbox init 10 file.txt 2.0 8.0 57. 80.```

- To get the next 50 points given some data stored in a file named 'data.txt' and save the new points to a file named 'next.txt':

```blackbox next 50 data.txt next.txt```

- To evaluate the best fit values for some data stored in a file named 'data.txt':

```blackbox analyze data.txt```


2. A sample workflow

Let's say you'd like to minimize your function over four parameters, with ranges (7., 11.), (0.1, 3.), (300., 800.) and (10., 300.). First, we need to construct our initial sample. Let's save that sample to a file named 'initial_sample.txt'. Let's grab 100 points in that range.

```blackbox init 100 initial_sample.txt 7. 11. 0.1 3. 300. 800. 10. 300.```

This gives us a file with one header line, then a list of points separated by spaces. It should look something like this:

```
# Param1 Param2 Param3 Param4
2.000000000000000111e-01 3.250000000000000111e-01 5.749999999999999556e-01 5.749999999999999556e-01
1.250000000000000000e-01 3.750000000000000000e-01 5.999999999999999778e-01 5.999999999999999778e-01
1.750000000000000167e-01 4.000000000000000222e-01 5.250000000000000222e-01 5.250000000000000222e-01
1.000000000000000056e-01 2.999999999999999889e-01 5.500000000000000444e-01 5.500000000000000444e-01
1.500000000000000222e-01 3.499999999999999778e-01 5.000000000000000000e-01 5.000000000000000000e-01
```

These points are then ready to be used for your models. Once you've run your models you must collect your data into a file which is identical to the one above, but an additional column containing the function values:

```
# Param1 Param2 Param3 Param4 Function_value
2.000000000000000111e-01 3.250000000000000111e-01 5.749999999999999556e-01 5.749999999999999556e-01 3.250000000000000111e-01
1.250000000000000000e-01 3.750000000000000000e-01 5.999999999999999778e-01 5.999999999999999778e-01 3.750000000000000000e-01
1.750000000000000167e-01 4.000000000000000222e-01 5.250000000000000222e-01 5.250000000000000222e-01 4.000000000000000222e-01
1.000000000000000056e-01 2.999999999999999889e-01 5.500000000000000444e-01 5.500000000000000444e-01 2.999999999999999889e-01
1.500000000000000222e-01 3.499999999999999778e-01 5.000000000000000000e-01 5.000000000000000000e-01 3.499999999999999778e-01
```

Let's say that this file is stored as 'data.txt'. Now we'd like the next set of points given that data. If we want to get the next 50 points and save those points to 'next.txt', we will run

```blackbox next 50 data.txt next.txt```

Blackbox defaults to Bayesian Optimization, but if we wished to use RBF fitting instead, we could drop add a method argument:

```blackbox next 50 data.txt next.txt --method rbf```

We could also explicitly tell Blackbox to use Bayesian optimization by sending the method argument 'bayes' rather than 'rbf'.

The **next** command also allows for plotting of the current fit with the positions of the new and former points. If we want to plot, we could use

```blackbox next 50 data.txt next.txt --plot plotname```

which will save a plot to 'plotname.png'. If we do a Bayes fit, we'll also get a plot of the uncertainties in the fit saved to 'plotname_err.png'.

If we would like to find the best fit values given our data, we can run **analyze**. We're again going to use Bayesian optimization:

```blackbox analyze data.txt```

This will return a list of pairs of numbers. These are the best fit values and the 1-sigma confidence intervals for each parameter. We can also tell **analyze** to plot the fits by appending 'plot' and a name to our command:

```blackbox analyze data.txt --plot plotname```

We can also plot the uncertainty by adding 'err', and we can designate labels for the parameters in the plot by adding 'label' followed by a list of labels:

```blackbox analyze data.txt plot --plotname --err --label Param1 Param2 Param3 Param4```

3. Other Tricks

You can set the output from both **init** and **next** to be in the proper format for Melanie's scripts by using the 'fmt' argument:

```blackbox init 100 initial_sample.txt 1e7 1e11 0.1 3. 300. 800. 10. 300. --format bh mlfid dmp1 dmp2```

Rather than the format shown above, this will yield a file which looks like this:

```
# bh mlfid dmp1 dmp2
bh,1.00e+07 mlfid,8.25e-01 dmp1,4.25e+02 dmp2,2.28e+02 
bh,1.00e+11 mlfid,1.55e+00 dmp1,3.00e+02 dmp2,1.55e+02 
bh,5.00e+10 mlfid,1.00e-01 dmp1,8.00e+02 dmp2,8.25e+01 
bh,7.50e+10 mlfid,2.27e+00 dmp1,6.75e+02 dmp2,3.00e+02 
bh,2.50e+10 mlfid,3.00e+00 dmp1,5.50e+02 dmp2,1.00e+01
```

In some cases it is useful to perform the sampling in log-space. If we wish to do this, we can use the 'log' argument:

```blackbox next 50 data.txt next.txt --log 0 3```

In this case, the '0' column and the '3' column will be logged as it runs through the sampler, but the returned values will be in lin-space. Note that we index the columns starting with '0', so if we have 'N' parameters, the acceptable parameters for '--log' are integers from 0 to N - 1, inclusive.

The arguments which you can use for each command can be found with short descriptions by running

```blackbox --help```

4. Background

There are two major algorithms which are used by Blackbox: Bayesian Optimization and Radial Basis Function fitting. These two methods are fundamentally different and must be described separately.

4a. Bayesian Optimization

At the heart of Bayesian optimization, we're trying to construct a probibilistic model of some function given that function's value at some points. To perform Bayesian optimization, we assume that the underlying function which we're minimizing can be described as a Gaussian Process with some covariance function. This assumption can fail if the function is not very well behaved and includes discontinuities or other nontrivial features. For our purposes, that assumption is likely good.

We assume that the covariance function of our Gaussian Process is a Gaussian (called the squared exponential or exponentiated quadratic in Machine Learning circles) with a white noise term. That is, it has the form

![f1]

This has 2 + N parameters when we have an N-dimensional space. This kernel, along with a mean function (Assumed constant) define the GP prior. From this information, we can use data to construct a posterior. After a short bit of math which is not described here, we find ourselves with neat expressions for the mean and standard deviation of the posterior throughout the space.

Through a bit more math, we can associate a likelihood with this posterior which can be used to judge the goodness of the prior we've used. We then vary the hyperparameters of the prior to maximize that likelihood, resulting in the best-fit Gaussian Process.

It is important to remember that the choice of the kernel will affect the goodness and types of fits that we can achieve. In this case our data tends to work well with the Gaussian kernel. There is a [menagerie](https://www.cs.toronto.edu/~duvenaud/cookbook/) of different kernels which are useful for fitting other functions. It is also important for us to understand the limits of the assumption of a constant mean in the prior. This assumption falls apart if the objective function diverges and therefore cannot be approximated by a constant even after substantial rescaling. Our chi-squared function grows greatly as we move away from the minimum. To use a constant mean in our case, we invert the data, fit to the inverse, then invert again. With proper rescaling, this fixes the data to fit to be of order unity.

Our sampling strategy will be to place points both near the minimum of some function associated with the Gaussian Process and somewhat far away from previously sampled points. The function which we minimize is the Lower-Confidence-Bound (LCB), which lies at the 99% lower confidence bound of the GP. 

![f2]

We define a length scale for the search in the manner of Knysh and Korkolis 2016, which imagines that the parameter-space volume is filled to a particular density by balls with a unknown radius. We can then solve for that radius, given our choice of density, the number of points we've sampled, and the volume of a unit d-sphere.

![f3]

When we're looking for new points, we will apply a constraint that each new point is further than this distance from any previously sampled point. If the sample distance is large, this naturally leads to a global-first search, while small distances lead to local-first searches. It is important to include a mixture of lengths to avoid falling into local minima too quickly. 

To vary the search distance, we follow the scheme from Regis and Shoemaker 2005 and vary the distance for different point in a single batch of new points. If we want to choose **M** new points and we are currently choosing the distance for the **m**-th point (starting at **m = 0**), then we set the density which is used above accordingly:

![f4]

This allows the very first point in the search to lie quite near to any other point, so it can sit at the minimum of the function. The next point must lie a short distance further and so on. There are two constants involved which can be set as parameters for the search. 'rho0' sets the assumed density of balls, and sets an overall scale for the search. A good value here is something of order unity. 'p' sets the shape of the power-law search pattern. If **p < 1**, the search become more global, while if **p > 1** the search becomes more local. A good value here is near **1**, and the default is **0.8**.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=K(x%2Cx')%20%3D%20A%20e%5E%7B-%5Csum_i%20(x'_i%20-%20x_i)%5E2%20%2F%20%5Cell_i%5E2%7D%20%2B%20%5Cdelta
<!--- K(x,x') = A e^{-\sum_i (x'_i - x_i)^2 / \ell_i^2} + \delta --->

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=LCB(%5Cvec%7Bx%7D)%20%3D%20%5Cmu(%5Cvec%7Bx%7D)%20-%201.96%20%5Csigma(%5Cvec%7Bx%7D)
<!--- LCB(\vec{x}) = \mu(\vec{x}) - 1.96 \sigma(\vec{x}) --->

[f3]: http://chart.apis.google.com/chart?cht=tx&chl=r%20%3D%20%5CBig%5B%20%5Cfrac%7B%5Crho%7D%7BN%20v_d%7D%20%5CBig%5D%5E%7B1%2Fd%7D
<!--- r = \Big[ \frac{\rho}{N v_d} \Big]^{1/d} --->

[f4]: http://chart.apis.google.com/chart?cht=tx&chl=%5Crho%20%3D%20%5Crho_0%20%5CBig%5B%20%5Cfrac%7Bm%20%2B%201%7D%7BM%7D%20%5CBig%5D%5Ep
<!--- \rho = \rho_0 \Big[ \frac{m + 1}{M} \Big]^p --->


