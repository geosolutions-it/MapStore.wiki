# Overview

Create a full customizable and pluggable Form widget for GeoSpatial selection with GeoCoder

* Overview
* Motivation
* Proposal
* Feedback
* Backwards Compatibility
* Voting

### Proposed By

Alessio Fabiani (afabiani)

## Assigned to Release

TBD, tentatively 1.5 or 1.6

## State

Choose one of: **Under Discussion**, In Progress, Completed, Rejected, Deferred

# Motivation

Developing MapStore for several customers, we identified a commonly used and required form widget very useful on a wide variety of projects.

Waht we propose to implement basically, is a pluggable and configurable form widget providing a set of selectors allowing the MapStore user to create a "Region Of Interest" on the map.

The widget will be fully pluggable and will allow a user to draw a ROI on the map using different methods selectable through a combo-box:

1. Square Bounding Box selection
2. Custom Polygon
3. A Circle
4. A Buffer
5. A GeoCoder

### Square Bounding Box selection

The user will be able to drow a sqaure bounding box on the map. The ROI will be represented by the LL-UR coordinates of the ebvelope.

### Custom Polygon

The user will be able to draw a polygon on the map. The double click will close the selection. The ROI will be represented by the geometry.

### A Circle

The user will be able to draw a circle on the map by selecting the center first and then the radius. The ROI will be represented by the geometry.

### A Buffer

The user will be asked for a point on the map and a buffer size in meters. The pluggable WPS service will compute the buffer and the new geometry will be drawn on the map. The ROI will be represented by the geometry.

### A GeoCoder

The GeoCoder will make use of the pluggable GeoServer WFS service.
The user will be able to choose between a single free-text location or an address plus a number.
Once the service has found the records, a drop-down list will be shown to the user. A click on the selected voice will add the geocoded geometry to a grid.

The grid shows all the geocoded locations selected by the user. The latter will be able to remove one or all the records from the grid, or add more records through the controller above.

If 2 or more geometries are present on the grid (selected by the user) the widget will make use of a pluggable GeoServer WPS JTS-Union process to create a single geometry collection. The ROI will be represented by the geometry.

# Proposal

## The SpatialSelectorField 

`TODO`

# Feedback

This section should contain feedback provided by PSC members who may have a problem with the proposal.

# Backwards Compatibility

The new code will be compatible with GXP and MapPanel. Should be therefore backward compatible with all versions of MapStore.

Notice that for the Buffer and GeoCode selectors, the widget will need the WPSClientManager connected to a GeoServer WPS instance and the WFSDataStore connected to a GeoServer WFS instance.

# Voting

Alessio Fabiani: +1