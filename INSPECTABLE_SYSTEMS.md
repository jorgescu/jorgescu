# Inspectable Systems

A collection of engineering experiments designed around observable state, reproducible tests and explicit verification boundaries. This overview documents the projects while their standalone source releases are pending.

## Chronos Lab — real-time scheduling
A simulator contrasts rate-monotonic scheduling and earliest-deadline-first on the same job workload. An independent tick-level comparison checks scheduler behavior. The experiment concerns logical execution and deadlines, not measured hardware timing.

## Faultline Queue — transactional recovery
A Java/PostgreSQL experiment replays a failure after a transaction commits but before a worker acknowledges completion. A historical integration run demonstrates recovery without a duplicated effect in its controlled fixture. The native integration suite passed in a later review, but a separate benchmark assertion failed during reconstruction. Its exact cause remains unresolved. The experiment does not establish exactly-once delivery to arbitrary external systems.

## Agent Trace Lab — runtime authorization
A deterministic executor records tool proposals, policy decisions and effects. A controlled fixture demonstrates denial of an unauthorized tool proposal with zero effects. This tests runtime enforcement rather than the reliability of a commercial language model.

## Machine Room — computer architecture
A processor simulator exposes instruction execution, program counter and flags, with a separate interpreter used for comparison. The workbench also explores memory and concurrency behavior. Its results describe a model, not measurements of a physical processor.

## Evaluation Lab — machine learning evaluation
A study using synthetic data separates evaluation partitions and calibration, and examines threshold choices on the same comparison cohort. This demonstrates evaluation methodology, not validated predictive performance on real customer data.

## Drum Interlock Lab — embedded control
A C/WebAssembly simulation of a drum controller exercises safety interlocks and fault injection. In the modeled scenario, opening the door activates a fault. Physical actuator behavior, hardware timing and safety certification are outside the verified scope.

## Verification scope
Local source suites were exercised for all six projects. Five achieved repeatable release artifact builds in the final reconstruction; the Faultline benchmark exception is noted above. Public CI, standalone source releases and anonymous browser demonstrations remain pending. No production service-level, customer adoption or hardware-validation claims are made.

[Back to the profile](README.md)
