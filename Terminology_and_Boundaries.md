# Terminology and Boundaries

This document defines the terminology and boundary conditions
used throughout the HALOS 1.0 specification.

The purpose of these definitions is to reduce ambiguity,
prevent misinterpretation,
and constrain unauthorized extensions of meaning.


## Terminology

### HALOS
HALOS refers exclusively to the specification defined
in this repository.

It does not refer to:
- an implementation,
- a software product,
- an organization,
- or an acting entity.

References to HALOS always indicate the structural specification,
not any instantiated system.


### Specification
A specification is a set of structural constraints
describing how behavior is generated.

A specification does not:
- guarantee outcomes,
- prescribe actions,
- or assert correctness.

HALOS is a behavioral specification.


### Behavior
Behavior refers to observable outputs or responses
produced under constrained conditions.

In HALOS, behavior is not evaluated by correctness,
utility, or optimality,
but by structural consistency.


### Environment
Environment refers to the contextual conditions
external to the specification
from which information is received.

The environment is not controlled by HALOS
and is not assumed to be complete, accurate, or stable.


### Layer
A layer is a structurally distinct role
within the HALOS specification.

Layers do not represent authority or hierarchy.
They represent constrained functions
with strictly defined directional relationships.


### Constraint
A constraint is a structural limitation
that restricts possible behavior.

Constraints do not encode values, goals, or preferences.
They define boundaries within which behavior may occur.


### Judgment
Judgment refers to normative evaluation,
decision-making, or responsibility-bearing choice.

HALOS does not perform judgment
and does not authorize its delegation.


## Boundary Definitions

### Non-Delegation
HALOS must not be used to justify
the delegation of human judgment,
responsibility, or accountability.

Any such use constitutes a violation
of the specification boundaries.


### Non-Authority
HALOS does not function as an authority.

It does not validate interpretations,
implementations, or applications.


### Non-Representation
No person, group, or system
may claim to represent HALOS.

All references to HALOS
must clearly distinguish between the specification
and any derived interpretation or system.


### Non-Extension
Terms defined in this document
must not be extended beyond their stated scope.

Reinterpretation or redefinition
that alters the boundaries of meaning
is outside the HALOS specification.


## Use of Language

Terminology in HALOS is intentionally minimal.

Ambiguity is reduced through constraint,
not through exhaustive definition.

Where interpretation remains possible,
the narrower reading is preferred.


## Stability

The terminology and boundaries defined here
are considered stable for HALOS 1.0.

Any change requires explicit versioning
and documentation.
