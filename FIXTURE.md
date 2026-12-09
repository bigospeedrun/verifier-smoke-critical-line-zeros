# Zeta zeros on the critical line smoke fixture

This repository is a maintainer smoke fixture of the [Big O Speedrun verifier](https://github.com/bigospeedrun/verifier)
(issue 264). It holds an unchanged copy of the package of Max Petersen (@mvp593) at
[mvp593/math@49832176e074330be9d9339073703871e7d887d9](https://github.com/mvp593/math/tree/49832176e074330be9d9339073703871e7d887d9),
the `critical-line-zeros` branch, with Max's own LICENSE (Apache-2.0) and NOTICE, which name the authors and licenses of
each part. This file is the only addition. No Lean file, license, notice or Lake file is changed.

The smoke runs the closed `critical-line-zeros` route on the package at the coefficient `19/27`. A mutation asks for a
larger coefficient on the same proof and must be refused. Both runs are test runs and post nothing.
