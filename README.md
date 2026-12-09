# dissmodel-sysdyn

[![PyPI](https://img.shields.io/pypi/v/dissmodel-sysdyn)](https://pypi.org/project/dissmodel-sysdyn/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23241506.svg)](https://doi.org/10.5281/zenodo.23241506)

System Dynamics models for [dissmodel](https://github.com/DisSModel/dissmodel).

This library provides a collection of System Dynamics models implemented using the `dissmodel` core.

## Installation

```bash
pip install dissmodel-sysdyn
```

or, for the development version, `pip install git+https://github.com/DisSModel/dissmodel-sysdyn`; from a clone, `pip install .` (`pip install ".[examples]"` for the Streamlit apps, `pip install ".[dev]"` for the tests).

## Models

The library includes a wide range of System Dynamics models:

*   **Epidemiology**: SIR Model.
*   **Ecology & Biology**: Predator-Prey (Lotka-Volterra), Yeast Growth, Daisyworld, Population Growth, Limited Growth, Chaotic Growth.
*   **Physics & Thermodynamics**: Coffee Cooling, Room Temperature, Tub (Stock/Flow).
*   **Complex Systems**: Lorenz Attractor, Homeostasis.
*   **Environment**: Mono Lake Water Balance.
*   **Stochasticity**: Random Walk.

## Verification against TerraME

Every model was run in TerraME 2.0.1 with the `sysdyn` package
([`terrame-goldens`](https://github.com/LambdaGeo/terrame-goldens) v0.1.0 ([10.5281/zenodo.23592970](https://doi.org/10.5281/zenodo.23592970)); the `sysdyn` goldens are the same in v0.2.0, [10.5281/zenodo.25017783](https://doi.org/10.5281/zenodo.25017783)).
For the 16 deterministic cases (13 models, some with two parameter sets),
the Python models give **the same doubles as TerraME at every step**, bit for
bit, for every variable TerraME records, except Daisyworld, whose fourth
roots go through the C library's `pow`: its last bit depends on the system
(the goldens come from the `terrame-docker` image, with glibc 2.27), so
Daisyworld agrees to about 15 significant digits and is compared with a
relative tolerance of 10⁻¹³. RandomWalk is compared by distribution. `tests/test_goldens.py` runs these comparisons
(`pytest -m golden`, under a second).

## Examples

The project includes several examples demonstrating how to run the models via CLI, Streamlit, or Jupyter Notebooks.

### CLI

To run a simple SIR model in the terminal:

```bash
python examples/cli/sysdyn_sir.py
```

### Streamlit

To explore all available models using an interactive web interface:

```bash
streamlit run examples/streamlit/sysdyn_all.py
```

### Notebooks (Educational)

We have developed a comprehensive suite of **14 educational notebooks** designed for students and researchers. Each notebook functions as a self-contained tutorial, including scientific context, mathematical formulations, and guided experiments.

Located in `examples/notebooks/`:

*   `sysdyn_sir.ipynb` - Epidemiological dynamics.
*   `sysdyn_predator_prey.ipynb` - Predator-prey interactions.
*   `sysdyn_daisyworld.ipynb` - Gaia hypothesis and albedo feedback.
*   `sysdyn_lorenz.ipynb` - Deterministic chaos and strange attractors.
*   `sysdyn_chaotic_growth.ipynb` - Logistic map and population chaos.
*   `sysdyn_yeast.ipynb` - Logistic growth with carrying capacity.
*   `sysdyn_coffee.ipynb` - Newton's Law of Cooling.
*   `sysdyn_mono_lake.ipynb` - Ecological water balance.
*   `sysdyn_homeostasis.ipynb` - Biological self-regulation.
*   `sysdyn_tub.ipynb` - Fundamental stock and flow concepts.
*   ... and more for every model in the library.

To run the notebooks:

```bash
jupyter notebook examples/notebooks/
```

## Citation

If you use dissmodel-sysdyn, please cite it:

> Costa, S. S., Santos Junior, N. de J., & Vale, M. D. (2026).
> *dissmodel-sysdyn: System Dynamics extension for DisSModel* (Version v0.3.0)
> [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25014321

To cite the software rather than a version, use the DOI that covers every
version and resolves to the latest one:
[10.5281/zenodo.23241506](https://doi.org/10.5281/zenodo.23241506).
The metadata is in [`CITATION.cff`](CITATION.cff) (GitHub shows it under
"Cite this repository").

## License

GPL-3.0-or-later; see [`LICENSE`](LICENSE). The models are ports of
TerraME's `sysdyn` package, which is distributed under GPL-3.0, so this
package carries the same license. Versions up to 0.2.0 were released
under MIT.
