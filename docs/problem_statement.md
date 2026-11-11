# Problem Statement: Executable Sustainable HR Policy Engine

## The Operational Problem
In modern organizations, human resources (HR) operational policies—such as work and rest scheduling constraints, workspace allocations, and sustainability preferences—are typically embedded directly into the core application code (hardcoded). Consequently, modifying a work/rest rule, a workspace condition, or a sustainability preference requires direct developer intervention, code recompilation, and system redeployment.

## The Research Idea
This project investigates a Model-Driven Engineering (MDE) approach to decouple HR policies from application code. By representing HR operational policies as explicit, typed models using a Domain-Specific Language (DSL), validating these models automatically, and executing them through a configurable policy interpreter, organizations gain the flexibility to evolve policies at the model level without rewriting the underlying software.

## Project Scope & Boundaries (Team 1)
- Included Policy Families: 
  1. Work and Rest (availability, shift duration, required rest intervals).
  2. Workspace Assignment (capacity, equipment, occupancy).
  3. Sustainability Constraints (resource indicators, estimated energy use, configurable preferences).
- Core Mechanisms: Policy modeling, TextX parsing, semantic validation, conflict detection, priority management, and explainable execution traces (decision traces).
- Exclusions: This project is a focused prototype of an executable policy engine, not a complete commercial HR Information System (HRIS).
