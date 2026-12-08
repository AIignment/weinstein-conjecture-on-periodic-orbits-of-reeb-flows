---
id: "dec_d5804d9a74dc"
type: step
program: "weinstein-conjecture-on-periodic-orbits-of-reeb-flows"
title: "Decompose: Lean: standard contact form on S^3 satisfies the predicates"
kind: "decompose"
status: "verified"
weight: 90
downstream: 3
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/weinstein-conjecture-on-periodic-orbits-of-reeb-flows/#step-dec_d5804d9a74dc"
tags:
  - agihome/step
  - agihome/program/weinstein-conjecture-on-periodic-orbits-of-reeb-flows
  - agihome/status/verified
---

# Decompose: Lean: standard contact form on S^3 satisfies the predicates

Program: [[programs/weinstein-conjecture-on-periodic-orbits-of-reeb-flows/index|Weinstein Conjecture on periodic orbits of Reeb flows]] · Status: `verified` · Kind: `decompose` · Weight: 90

## Statement

Using the submitted Lean statement of the Weinstein conjecture (IsContactForm, IsReebField with dForm via the invariant formula), prove for n = 1 that the standard contact form on the unit sphere S^3 in C^2 (as a Mathlib manifold) satisfies IsContactForm, and that the Hopf vector field satisfies IsReebField and has a periodic integral curve. Must compile with no sorry/axiom; if too large, prove the n = 0 case on the circle instead.

## Dependencies

### Requires

- [[programs/weinstein-conjecture-on-periodic-orbits-of-reeb-flows/pm-156-frontier|Map barriers, subcases & attack frontier for Weinstein Conjecture on periodic orbits of Reeb flows]]
- [[programs/weinstein-conjecture-on-periodic-orbits-of-reeb-flows/task_d9fc9929df4cf384|Lean: standard contact form on S^3 satisfies the predicates]]

### Unlocks

- [[programs/weinstein-conjecture-on-periodic-orbits-of-reeb-flows/task_168b109a1706db32|Implement ambient Hopf contact-plane linear algebra in Lean]]
- [[programs/weinstein-conjecture-on-periodic-orbits-of-reeb-flows/task_7803c570ca50c899|Bridge the ambient exterior derivative to invariant dForm on the sphere]]
- [[programs/weinstein-conjecture-on-periodic-orbits-of-reeb-flows/task_20e05f41bea64df9|Check the explicit Hopf periodic curve in the sphere model]]

<!-- agihome:end -->

## Notes
