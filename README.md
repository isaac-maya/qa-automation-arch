# QA Automation Architecture

A reference architecture for a shared QA automation platform built on Jenkins, Ansible, Ubuntu, LXD containers and Robot Framework.

## Problem

Teams often end up with siloed automation that only one or two people can maintain. This repository is a reference design for a shared system that can create, run and tear down isolated test environments from one place.

## Components

- **Jenkins** is the automation server and runs four pipelines: API, backend, UI and a shared test pipeline.
- **Ansible** provisions a Jenkins controller and separate API and UI agents.
- **LXD** provides isolated containers for parallel test execution.
- **Robot Framework** holds the example test suites in `tests/` (API, backend, UI).

## Repository layout

- `ansible_playbooks/`: controller, API agent and UI agent playbooks.
- `jenkins_pipelines/`: pipeline definitions.
- `tests/`: Robot Framework example suites.
- `setup_controller.sh`, `setup_api_agent.sh`, `setup_ui_agent.sh`: setup entry points.
- `hosts.ini`: example Ansible inventory.

## Setup

The original setup target was Ubuntu 24.04 with LXD ready on the host. Read the playbooks and scripts before running them; they are reference configuration, not a one-click installer. The example inventory in `hosts.ini` must be replaced with your own hosts.

## Status and limits

This is a reference architecture from a pilot implementation, not a maintained product. The original pilot reported coverage and cycle-time improvements, but raw run logs are not included in this repository, so treat any such figures as historical notes rather than reproducible benchmarks. No CI job is included here because the stack depends on LXD and Jenkins hosts.

## License

MIT. See `LICENSE`.
