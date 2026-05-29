# Agent Configurations

This folder keeps project setup notes and helper commands in one place.

Important: the real `pyproject.toml` must stay in the project root because
`pip install .` only looks for `pyproject.toml` in the current project folder.

Files in this folder:

- `README.md` explains the configuration folder.
- `Makefile` stores common project commands.
- `pyproject.toml` is a reference copy of the root packaging file.

Project Structure
1.  this project split by business capability:
research = find and compile information
writing = create and improve content
