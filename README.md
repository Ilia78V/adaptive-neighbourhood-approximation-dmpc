# Adaptive Neighbourhood Approximation for ADMM-Based Distributed MPC

This repository is the umbrella project for the programming project **Adaptive Neighbourhood Approximation for ADMM-Based Distributed Model Predictive Control**.

The project studies two adaptive extensions of neighbourhood approximation in ADMM-based Distributed Model Predictive Control (DMPC):

1. **Regional approach** — spatially selective activation of neighbourhood approximation in selected regions of the agent network.
2. **Iteration-based approach** — adaptive switching of neighbourhood approximation during the ADMM iterations based on residual information.

## Repository structure

This umbrella repository links the two implementation repositories used in the project:

| Approach | Implementation | Repository |
|---|---|---|
| Regional approach | MATLAB DMPC framework | [`Ilia78V/DMPC`](https://github.com/Ilia78V/DMPC) |
| Iteration-based approach | Modified C++ GRAMPC-D framework | [`Ilia78V/grampc-d-master_ilia`](https://github.com/Ilia78V/grampc-d-master_ilia) |

Recommended local structure:

```text
adaptive-neighbourhood-approximation-dmpc/
├── README.md
├── regional-matlab-dmpc/        # submodule: Ilia78V/DMPC
└── iteration-based-grampcd/     # submodule: Ilia78V/grampc-d-master_ilia
```

## Adding the implementation repositories as submodules

From the root of this repository, run:

```bash
git submodule add -b master https://github.com/Ilia78V/DMPC.git regional-matlab-dmpc
git submodule add -b master https://github.com/Ilia78V/grampc-d-master_ilia.git iteration-based-grampcd

git add README.md .gitmodules regional-matlab-dmpc iteration-based-grampcd
git commit -m "Add project structure and implementation submodules"
git push
```

After cloning this umbrella repository later, initialize the submodules with:

```bash
git clone --recurse-submodules https://github.com/Ilia78V/adaptive-neighbourhood-approximation-dmpc.git
```

or, if the repository was already cloned without submodules:

```bash
git submodule update --init --recursive
```

## Project overview

The work builds on ADMM-based DMPC and the neighbourhood approximation concept used in GRAMPC-D. Instead of applying neighbourhood approximation statically and uniformly, the project investigates selective activation strategies:

- The **regional approach** activates neighbourhood approximation only in selected areas of the network topology.
- The **iteration-based approach** switches neighbourhood approximation during the ADMM iteration loop when residual-based indicators suggest that additional neighbour information is useful.

The benchmark system used in the project is a coupled water-tank network, where the adaptive methods are compared against the default ADMM-based DMPC formulation and the static neighbourhood-approximation baseline.

## Related implementation repositories

- MATLAB regional framework: https://github.com/Ilia78V/DMPC
- Modified GRAMPC-D framework for iteration-based switching: https://github.com/Ilia78V/grampc-d-master_ilia
