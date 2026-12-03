---
title: IDDMBSE
description: Integrating data-driven and model-based systems engineering for trusted autonomous cyber-physical systems
importance: 1
status: # TODO(lab): active or completed; leave empty to show no status
code: https://github.com/SEIL-ISR/IDDMBSE
people: [john-baras, sai-sandeep-damera, ryan-matheu, clinton-enwerem, praveen-kumar-menaka-sekar] # TODO(lab): confirm the team; these are the lab members among the paper's authors
image: assets/img/projects/iddmbse-framework.svg # shown beside the project on /projects/
---

<!-- TODO(lab): confirm this text; it and the figures are taken from the README of SEIL-ISR/IDDMBSE -->

IDDMBSE extends the MBSE V-process with a data-driven loop at every step. SysML is the central representation, and three open-source tools close the loop: PERFECT maps a SysML architecture to an executable ROS 2 autonomy stack and evaluates it at scale, TRADES-X explores the design space in a model-based stage followed by a data-driven one, and VERITAS verifies a candidate formally, statistically and at runtime. A Trusted Autonomous Ground Robot in a contested-terrain Isaac Sim test range demonstrates the chain end to end.

{% include figure.liquid loading="eager" path="assets/img/projects/iddmbse-framework.svg" class="img-fluid" caption="The IDDMBSE process flow over the MBSE V-process." zoomable=true %}

{% include lab/media.liquid path="assets/media/iddmbse/toolchain.svg" caption="The IDDMBSE tool chain." zoom=true %}

## The tools

### PERFECT: SysML-to-ROS 2 performance evaluation

A server hosts the component library, the experiment database and a REST plus WebSocket API; a job queue dispatches experiments to distributed runners, each of which executes an experiment directory's `experiment.py` (a Gazebo or Isaac Sim launch, or a ROS-free simulation) and streams the trial results back. A design is a set of component implementations, an environment an instantiated template, an experiment their union, a trial one run. The SysML model binds to it through the component/implementation split ([details](https://github.com/SEIL-ISR/IDDMBSE/blob/main/perfect/docs/sysml-binding.md)). Source: [`perfect/`](https://github.com/SEIL-ISR/IDDMBSE/tree/main/perfect).

<div class="lab-media-pair">
{% include lab/media.liquid path="assets/media/iddmbse/perfect.svg" caption="PERFECT architecture." zoom=true %}
{% include lab/media.liquid path="assets/media/iddmbse/range-replay.gif" caption="PERFECT driving the range: eight headless Isaac Sim traverses replayed with the STL observer's verdict lamps." %}
</div>

### TRADES-X: hybrid design-space exploration

A model-based optimization stage (Julia: enumeration, a greedy submodular search, Pareto filtering over catalogue attributes) prunes the design space to a frontier; a data-driven stage submits the survivors to PERFECT as a campaign over scenario environments, collects the trial table over the API and ranks the designs with a Multi-Attribute Value Function whose attributes are partitioned a priori into what the models prove and what the data measures. Automatic differentiation ranks the requirements by sensitivity. Source: [`trades-x/`](https://github.com/SEIL-ISR/IDDMBSE/tree/main/trades-x).

<div class="lab-media-pair">
{% include lab/media.liquid path="assets/media/iddmbse/trades-x.svg" caption="TRADES-X two-stage architecture." zoom=true %}
{% include lab/media.liquid path="assets/media/iddmbse/mavf-ranking-flip.gif" caption="The ten sensor-suite designs re-ranked as PERFECT's 180 trials arrive." %}
</div>

### VERITAS: three-module verification

A model-based module translates SysML state machines and behavior trees into UPPAAL timed automata and runs the model checker; a data-driven module computes failure rates with confidence bounds and STL-robustness statistics over any PERFECT campaign database; a runtime module monitors a deployed stack with an STL observer and a temporal-behavior-tree monitor, live on a ROS 2 graph or replayed over recorded trajectories. Source: [`veritas/`](https://github.com/SEIL-ISR/IDDMBSE/tree/main/veritas).

<div class="lab-media-pair">
{% include lab/media.liquid path="assets/media/iddmbse/veritas.svg" caption="VERITAS three-module pipeline." zoom=true %}
{% include lab/media.liquid path="assets/media/iddmbse/bt-to-automaton.gif" caption="A behavior tree becoming its UPPAAL template network, with the verdicts." %}
</div>

## Showcases

Every animation is rendered from data in the [IDDMBSE repository](https://github.com/SEIL-ISR/IDDMBSE) by a script beside it.

<div class="lab-media-pair">
{% include lab/media.liquid path="assets/media/iddmbse/rarrt-tree-growth.gif" caption="RRT* and the risk-averse RA-RRT* growing from the same seed on the hard rock field (case study A2)." %}
{% include lab/media.liquid path="assets/media/iddmbse/conformal-regions.gif" caption="The robot planning on raw detections collides; planning on conformal regions it reaches the goal (case study B2)." %}
{% include lab/media.liquid path="assets/media/iddmbse/rarrt-noise-sweep.gif" caption="Five planner policies over three rock fields as the noise rises, from PERFECT's 300-trial table." %}
{% include lab/media.liquid path="assets/media/iddmbse/multirobot-room.gif" caption="The three robots, their station windows, the separation breach and the robustness written back." %}
</div>
