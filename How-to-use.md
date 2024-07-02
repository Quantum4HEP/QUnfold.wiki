## Table of contents

- [Unfold with QUnfoldQUBO](#unfold-with-qunfoldqubo)
  - [Initial Setup](#initial-setup)
  - [Simulated annealing](#simulated-annealing)
  - [Hybrid solver](#hybrid-solver)
  - [Quantum annealing](#quantum-annealing)
  - [Other features](@other-features)
- [Error computation](#error-computation)
- [$\chi^2$ computation](#chi2-computation)
- [Plot result](#plot-result)
- [ROOT converters](#rootconverters)

## Unfold with QUnfoldQUBO

### Initial Setup

To construct a `QUnfoldQUBO` object you must provide measured distribution, response matrix and value of the regularization parameter. To generate random data for unfolding:

```python
import numpy as np

# Set data parameters
num_entries = 40000
num_bins = 16
min_bin = -8.0
max_bin = 8.0
bins = np.linspace(min_bin, max_bin, num_bins + 1)

# Set random generation parameters
seed = 42
np.random.seed(seed)
mean = 0.0
std = 2.6
mean_smear = -0.3
std_smear = 0.5

# Generate and normalize response matrix
mc_data = np.random.normal(loc=mean, scale=std, size=num_entries)
reco_data = mc_data + np.random.normal(loc=mean_smear, scale=std_smear, size=num_entries)
response, _, _ = np.histogram2d(reco_data, mc_data, bins=bins)

# Generate random true data
true_data = np.random.normal(loc=mean, scale=std, size=num_entries)

# Apply gaussian smearing to get measured data
meas_data = true_data + np.random.normal(loc=mean_smear, scale=std_smear, size=num_entries)

# Generate truth and measured histograms
true, _ = np.histogram(true_data, bins=bins)
measured, _ = np.histogram(meas_data, bins=bins)
```

The response matrix must be normalized before unfolding, this is required for the correct binary encoding procedure. In case your default response matrix is not normalized, you can normalize it in this way:

```python
from QUnfold.utility import normalize_response

mc_truth, _ = np.histogram(mc_data, bins=bins) # Bin entries of mc_data
response = normalize_response(response, mc_truth)
```

Now you can prepare the unfolder:

```python
from QUnfold import QUnfoldQUBO

unfolder = QUnfoldQUBO(response, meas, lam=0.1)
unfolder.initialize_qubo_model()
```

From this moment you can choose how to unfold.

### Simulated annealing

If the unfolding is performed using a simulated annealer (in this way you are not required being connected to a quantum computer since a D-Wave simulator is used):

```python
unfolded_SA, error_SA, cov_SA, corr_SA = unfolder.solve_simulated_annealing(num_reads=10, num_toys=100)
```

The solver returns the unfolded distribution with the corresponding error and covariance and correlation matrices for $\Chi^2$ computation.

The `num_reads` parameter is used to compute a more precise solution: the unfolding is performed for each read and at the end the best value of the unfolding which correspond to the solution with minimal energy is keep. However, a too large value of this parameter can lead to a consistent loss in the time performances.

The `num_toys` parameter is related to the error computation and will be explained in the [next](#error-computation) section.

### Hybrid solver

If the unfolding is performed using the hybrid solver you need to simply use this method instead:

```python
unfolded_HYB, error_HYB, cov_HYB, corr_HYB = unfolder.solve_hybrid_solver(num_toys=100)
```

and in this way you would require being connected to a D-Wave quantum computer.

### Quantum annealing

Finally, if you want to use a full quantum solver you must proceed in this way:

1) Set up the quantum device

```python
unfolder.set_quantum_device(
    device_name="Advantage_system6.4",
    dwave_token="<your_dwave_token>",
)
unfolder.set_graph_embedding()
```

Where:
- `device_name` is the name of the quantum device you want to use. If not selected, the less busy D-Wave quantum device is used.
- `dwave_token` is your personal access token got from the D-Wave platform.

The first line of the code is used to setup the device, while the second one is used to prepare the graph for the problem embedding.

2) Print extra information

```python
print("DWave_device =", unfolder._sampler.solver)
print("num_physical_qubits =", unfolder.num_physical_qubits)
```

The number of physical qubits is very useful to understand how big your problem is (in terms of qubits) before proceeding with unfolding.

3) Unfold:

```python
unfolded_QNT, error_QNT, cov_QNT, corr_QNT = unfolder.solve_quantum_annealing(num_reads=100, num_toys=100)
```



### Other features

Once the model has been initialized, in order to have an idea of the complexity of the problem, you can print the number of logical qubits required to unfold:

```python
unfolder.num_log_qubits
```

This number is useful in the case of simulated annealing and hybrid solver because you don't have direct access to the number of physical qubits required.

If you want to print the ground-state energy of the solution:

```python
unfolder.compute_energy(unfolded_HYB)
```

Finally, to get $\Chi^2$ with respect to the truth distribution:

```python
compute_chi2(unfolded_SA, truth, cov_SA)
```

## Error computation

The error of the unfolded distribution can be computed in two different ways

- **Standard**: if the `num_toys` parameter is set to 1 the STD of the number of entries of each bin is used as error in each bin. In this case, covariance and correlation matrices are set to `None`.
- **Toys procedure**: if the `num_toys` parameter is set to a value N larger of 1, N pseudo-experiments are performed. In each iteration, a smearing is added to the measured distribution and the unfolding procedure is repeated every time. At the end, the covariance and correlation matrices are extracted from the results of each iteration and the error is computed as the square-root of the diagonal of the covariance matrix.

The mathematical formula used to compute the covariance matrix is the following:

$\text{cov}(X, Y) = \frac{\sum_{i=1}^{n} (X_i - \bar{X})(Y_i - \bar{Y})}{n-1}$

where:
- $n$ is the number of observations
- $X_i$ and $Y_i$ are individual observations in variables $X$ and $Y$,
- $\bar{X}$ and $\bar{Y}$ are the means of variables $X$ and $Y$, respectively.

While the correlation matrix is computed as:

$\text{corr}(X, Y) = \frac{\text{cov}(X, Y)}{\sigma_X \cdot \sigma_Y}$

where $\sigma_X$ and $\sigma_Y$ are the standard deviations of $X$ and $Y$, respectively.

## $\chi^2$ computation

$\Chi^2$ is computed in two different ways:

- **Covariance is None**: in this case a simple $\Chi^2$ test-statistic is performed using the [Scipy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.chi2.html) pre-built function.
- **Covariance is not None**: in this case the following formula is used: $\Chi^2 = V^T \times Cov^{-1} \times V$
where $V$ is the vector of residuals, defined as the difference between the measured and the truth distribution.

## QUnfoldPlotter

After unfolding, you can plot the result in your own way, but if you want to quickly check everything is ok and compare your result with the expected truth distribution you can use the built-in plotter:

```python
from QUnfold import QUnfoldPlotter
from QUnfold.utility import compute_chi2

plotter = QUnfoldPlotter(
    response=response,
    measured=meas,
    truth=truth,
    unfolded=unfolded_SA,
    error=error_SA,
    binning=bins,
    chi2=compute_chi2(unfolded_SA, truth, cov_SA),
)
```

to visualize the result:

```python
plotter.plotResponse("img/examples/numpy_simulated_annealing/response.png")
plotter.plot("img/examples/numpy_simulated_annealing/comparison.png", "SA") # latter term is used for the legend entry label of unfolding
```

or to save it:

```python
plotter.saveResponse("img/examples/numpy_simulated_annealing/response.png")
plotter.savePlot("img/examples/numpy_simulated_annealing/comparison.png", "SA")
```

## ROOT converters

If you are using [ROOT](https://root.cern/), you can convert your inputs in order to be compatible with `QUnfold`. Converters are available for

- `TH1` to array
- `TVector` to array
- `TH2` to array
- `TMatrix` to array

Let's see a complete example:

```python
from QUnfold.utility import TH1_to_numpy, TH2_to_numpy

# You load some input data as ROOT types
# ...

# Convert them for QUnfold input
truth = TH1_to_numpy(truth)
meas = TH1_to_numpy(meas)
response = TH2_to_numpy(response)

# Same as before
# ...
```

If you are trying to convert a [`RooUnfold`](https://github.com/roofit-dev/RooUnfold) matrix:

```python
from QUnfold.utility import TMatrix_to_numpy

response = TMatrix_to_numpy(response.Mresponse(norm=True))
```

this passage is required in order to keep the matrix correctly normalized.