## Table of contents

- [Unfold with QUnfoldQUBO](#unfold-with-qunfoldqubo)
- [Error computation](#error-computation)
- [Hyperparametrization](#hyperparametrization)
- [Plot result](#plot-result)
- [ROOT converters](#rootconverters)

## Unfold with QUnfoldQUBO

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

Once the model has been initialized, in order to have an idea of the complexity of the problem, you can print the number of logical qubits required to unfold:

```python
print(unfolder.num_log_qubits)
```

From this moment you can choose how to unfold. If the unfolding is performed using a simulated annealer (in this way you are not required being connected to a quantum computer since a D-Wave simulator is used):

```python
unfolded_SA, error_SA = unfolder.solve_simulated_annealing(num_reads=100)
```

The `num_reads` parameter is used to compute a more precise solution: the unfolding is performed for each read and at the end the mean value of each unfolding, performed over the total value of `num_reads`, is obtained.

better approximate the real solution of the problem: the larger it is, the more precise it is the solution. However, a too large value can lead to a consistent loss in the time performances. Our suggestion is to keep it among 100 and 200 reads maximum.

If instead the unfolding is performed using the hybrid or quantum solver you need to use this method:

```python
unfolded_HYB, error_HYB = unfolder.solve_hybrid_solver()
unfolded_QNT, error_QNT = unfolder.solve_quantum_annealing(num_reads=100)
```

and in this way you would require being connected to a D-Wave quantum computer.

If you want to print the ground-state energy of the solution:

```python
unfolder.compute_energy(unfolded_HYB)
```

## Error computation

The error is computed differently regarding the type of unfolding which is performed:

- Simulated annealing: the error is computed as the standard deviation of the mean value obtained after the `num_reads` procedure.
- Hybrid solver: work in progress.

## Hyperparametrization

If you are not sure which lambda value you need in order to converge to the correct solution you can pass a list to the `QUnfoldQUBO` constructor:

```python
unfolder = QUnfoldQUBO(response, meas, lam=range(0.1, 1.0, 0.1))
```

in this way a raw hyperparametrization will be performed in order to find the best solution: the unfolding is computed for each $\lambda$ value and the result with the lowest ground-state energy is keept.

:warning: This feature is currently work in progress.

## QUnfoldPlotter

After unfolding, you can plot the result in your own way, but if you want to quickly check everything is ok and compare your result with the expected truth distribution you can use the built-in plotter:

```python
from QUnfold import QUnfoldPlotter

plotter = QUnfoldPlotter(
    response=response,
    measured=meas,
    truth=truth,
    unfolded=unfolded_SA,
    error=error_SA,
    binning=bins,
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

$\chi^2$ are computed among the unfolded and the truth distribution, in order to check how well the unfolding has converged.

:warning: This $\chi^2$ are computed without considering covariance and correlation matrices for the moment.

## ROOT converters

If you are using [ROOT](https://root.cern/), you can convert your inputs in order to be compatible with `QUnfold`. Converters are available for

- `TH1` to array
- `TVector` to array
- `TH2` to array
- `TMatrix` to array

Let's see a complete example:

```python
from QUnfold.utility import TH1_to_array, TH2_to_array

# You load some input data as ROOT types
# ...

# Convert them for QUnfold input
truth = TH1_to_array(truth)
meas = TH1_to_array(meas)
response = TH2_to_array(response)

# Same as before
# ...
```

If you are trying to convert a [`RooUnfold`](https://github.com/roofit-dev/RooUnfold) matrix:

```python
from QUnfold.utility import TMatrix_to_array

response = TMatrix_to_array(response.Mresponse(norm=True))
```

this passage is required in order to keep the matrix correctly normalized.