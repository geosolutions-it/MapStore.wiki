# Overview

New widget and plugin to implement reverse geocoder functionality through WFS queries.
New widget and plugin integrating this reverse geocoder and the related [WFS based geocoder](https://github.com/geosolutions-it/MapStore/wiki/Proposal-%235%3A-Geocoder-based-on-WFS-spatial-selectors)

### Proposed By

Mauro Bartolomeoli (mbarto)

Alejandro Díaz (alediator)

## Assigned to Release

MapStore 1.6

## State

Choose one of: Under Discussion, **In Progress**, Completed, Rejected, Deferred

# Motivation

We would like to have a generic reverse geocoder that uses WFS to search addresses on map. We would also like to integrate this reverse geocoder and the WFS geocoder in a single plugin with both functionalities in an accordion panel.

# Proposal

Here a diagram of the reverse geocoder plugin integrated in an accordion with the geocoder:

![](https://31.media.tumblr.com/a9a58bc17f2efb391ccb3e2bcc016e4d/tumblr_n20qb1DOFY1tv3ui9o2_1280.png)

and here one with the geocoder in the new accordion:

![](https://24.media.tumblr.com/a0ed0b9c485af75c7457a46af5c74dba/tumblr_n20qb1DOFY1tv3ui9o1_1280.png)

# Feedback

This section should contain feedback provided by members who may have a problem with the proposal.

# Backwards Compatibility

The new code will be compatible with GXP and MapPanel. Should be therefore backward compatible with all versions of MapStore.

# Voting

Alejandro Díaz: +1

Mauro Bartolomeoli: +1