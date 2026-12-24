<img src="./banner.png" width="100%" alt="Finite-time Stability">

# Harshal Oza

**Control-systems engineer and deep-tech founder.** Nonlinear control, robotics, industrial automation and AI, taken from research to deployment.

[Website](https://harshaloza.com) · [Blog](https://blog.harshaloza.com/blog/) · [Google Scholar](https://scholar.google.com/citations?user=_xT5hoUAAAAJ) · [ORCID](https://orcid.org/0000-0001-7745-2281) · [LinkedIn](https://www.linkedin.com/in/harshaloza/) · [Consulting](https://harshaloza.com/consulting)

<p align="center">
  <a href="https://github.com/harshalaptraise/delta-hil">
    <img src="https://raw.githubusercontent.com/harshalaptraise/delta-hil/master/docs/hero.gif" width="760" alt="Two ABB IRB 360 delta robots driven by a real Beckhoff TwinCAT PLC, velocity-matched conveyor tracking in NVIDIA Isaac Sim">
  </a>
</p>
<p align="center"><em>A real Beckhoff TwinCAT PLC driving two ABB IRB 360 deltas in simulation. The controller is real; only the plant is swapped.</em></p>

I turn physical-engineering problems into working systems. My path runs from shop-floor motion control (B&R, Bechtel), through a University of Kent PhD on finite-time and sliding-mode control of impact systems, to founding robotics and AI ventures. Today I co-create AI-first applications at [Upsquare Technologies](https://upsquarecs.com/) and co-founded the Upsquare Research Lab.

The habit that ties it together: I apply control-theoretic rigour (provable, verifiable convergence) to machines, to the process of research, and now to directing AI coding agents on physical-engineering work.

## Open work

### [delta-hil](https://github.com/harshalaptraise/delta-hil): hardware-in-the-loop digital twin

Two ABB IRB 360 delta robots run a continuous conveyor-tracking pick-and-place cell, closed around a real Beckhoff TwinCAT PLC.

- **One controller, swappable plant.** The same controller and TwinCAT program drive Isaac Sim (RTX), a GPU-free browser viewer, MuJoCo contact physics and Rapier (WASM) physics. `git diff` on the controller across backends is empty.
- **Sampled-data honesty.** The simulator steps off the PLC's own clock; measured ADS round trip is about 2 ms with σ ≈ 0.25 ms.
- **Runs on a laptop.** No GPU and no PLC needed for the browser viewer and the test suite.
- **A fixed constitution.** Seven first principles, each tied to an eval; every module cites them by number.

Start here: [interactive digital-twin course](https://harshalaptraise.github.io/delta-hil/course/) · write-up: *First Principles in Motion* on the [blog](https://blog.harshaloza.com/blog/)

### [biped](https://github.com/harshalaptraise/biped): reproducing my own ICRA 2014 paper with an AI agent

<img align="right" src="https://raw.githubusercontent.com/harshalaptraise/biped/master/biped_walking.gif" width="300" alt="Seven-link planar biped walking under a twisting second-order sliding-mode controller">

A standalone Python reproduction of *Finite time tracking of a fully actuated biped robot with pre-specified settling time* (Oza, Orlov, Spurgeon, Aoustin, Chevallereau, IEEE ICRA 2014).

- Seven-link planar biped with full Lagrangian dynamics.
- Twisting second-order sliding-mode controller with a settling time tuned a priori.
- Reference gait from an offline trajectory optimisation (Bézier joint angles, sthenic cost), with a hand-rolled augmented-Lagrangian solver when scipy is absent.

It converged in about three rounds of first-principles correction. The settling time of the whole activity was an afternoon. Write-up: *The settling time of AI-assisted research*.

<br clear="right">

### [InteractionBot](https://github.com/harshalaptraise/InteractionBot): voice-based drug interaction checker

A voice interface for pharmacists and physicians, backed by a Neo4j knowledge graph and shipped as Docker images.

## How I work

**The Calibration Protocol** is my pre-flight for any AI-assisted engineering task:

1. State the domain's 3 to 7 first principles.
2. Get them confirmed. From then on they are a constitution, not to be silently violated.
3. Derive yardsticks and pass/fail evals from those principles only: a number, a diff, a cited source line.
4. Do the work and self-score against the evals.

Three rules follow from it:

- A rule without a test is a suggestion.
- Acceptance requires evidence, not assurance. Physical plausibility is a first-class test.
- Mock first, then swap in the real thing one layer at a time.

## Research

PhD, University of Kent (2012): *Uniform Finite Time Stabilisation of Non-smooth and Variable Structure Systems with Resets*, supervised by Sarah K. Spurgeon and Yury V. Orlov. [DOI](https://doi.org/10.22024/UniKent/01.02.94567)

| Stream | Representative work |
|---|---|
| Finite-time and sliding-mode control | Uniform finite-time stabilisation of planar systems, *SIAM J. Control Optim.* 2015; settling-time tuning for the twisting controller, *IMA J. Math. Control Inf.* 2012 |
| Robotics | Finite-time tracking of a fully actuated biped, ICRA 2014; robust finite-time control of a helicopter in turbulence, *IEEE Control Systems Letters* 2020 |
| Cross-domain | Finite-time stability analysis of psoriasis pathogenesis, *Int. J. Control* 2017 |

Full list and citations on [Google Scholar](https://scholar.google.com/citations?user=_xT5hoUAAAAJ).

## Also building

Most of my current work lives in private repositories:

- **Industrial visual inspection** that trains at site and runs on a single industrial PC with a fail-safe line stop.
- **Manufacturing-execution digitisation** for food production, built for unreliable networks.
- **More digital twins**, including a palletizer cell with per-link articulation from CAD.
- **Robotics program synthesis** from zero external data, where a physics twin is the only teacher.

## Background

| | |
|---|---|
| Now | [Upsquare Technologies](https://upsquarecs.com/) and Upsquare Research Lab: AI-first applications; [Robotechmech Solutions Pvt Ltd](https://www.robotechmech.com): robotics and industrial automation |
| 2021 | Created [Knolzi](https://knolzi.ai/), an AI-powered knowledge-delivery platform for universities |
| Patent | High-speed robotic cookie inspection with a vision-guided delta robot; founded [Robotechmech Solutions](https://www.robotechmech.com) |
| 2015 to 2021 | Academia: built a robotics lab, a fabrication shop and a rapid-control-prototyping lab |
| 2007 to 2015 | PhD and postdoc in nonlinear control, University of Kent |
| 2003 to 2006 | B&R Industrial Automation (now ABB) and Bechtel UK |

## Talk to me

I consult on robot, PLC, vision and IIoT systems. Reach me through [harshaloza.com](https://harshaloza.com/#contact) or [LinkedIn](https://www.linkedin.com/in/harshaloza/).
