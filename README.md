# InterMol

A Python framework for converting molecular simulation files between different MD engines (GROMACS, LAMMPS, DESMOND, AMBER, CHARMM).

## Installation

This project uses [uv](https://docs.astral.sh/uv/) for package management.

```bash
# Clone the repository
git clone <repo-url>
cd interMol

# Create a virtual environment and install dependencies
uv sync

# Run the CLI
uv run intermol --help
```

## Usage

```bash
# Convert GROMACS files to all other formats
uv run intermol --gro_in input.gro input.top --gromacs --lammps --desmond --amber

# Convert LAMMPS to GROMACS
uv run intermol --lmp_in input.input --gromacs
```

## Development

```bash
# Install with dev dependencies
uv sync --group test

# Run tests
uv run pytest tests/ -v
```

## Citation

If you make use of InterMol in scientific publications, please cite:

Shirts, M.R., Klein, C., Swails, J.M. et al. J Comput Aided Mol Des (2016). doi:10.1007/s10822-016-9977-1
