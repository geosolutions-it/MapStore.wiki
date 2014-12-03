# Overview

Support MapStore Extensions that can be used to build custom applications using a core MapStore together with custom plugins and templates, without the need to create a MapStore branch.

* Overview
* Motivation
* Proposal
* Feedback
* Backwards Compatibility
* Voting

### Proposed By

Mauro Bartolomeoli (mbarto)

## Assigned to Release

TBD, tentatively 1.7

## State

Choose one of: **Under Discussion**, In Progress, Completed, Rejected, Deferred

# Motivation

Developing MapStore for several customers, we identified the necessity to build custom plugins and templates that cannot be generalized for common use (and so integrated in the master MapStore repo).

The usual pattern is to create a new branch of MapStore, where the custom stuff resides, together with a full copy of MapStore.

This can be difficult to mantain if we want to be always in synch with the MapStore master.

The issue can be solved using two different repositories for MapStore and the custom stuff. The custom stuff will be packaged into a standard structure, to create a MapStore Extension.

# Proposal

## The MapStore Extension mechanism

# Feedback

This section should contain feedback provided by members who may have a problem with the proposal.

# Backwards Compatibility



# Voting

Mauro Bartolomeoli: +1  
Lorenzo Natali: 
Lorenzo Pini: 
Tobia Di Pisa: