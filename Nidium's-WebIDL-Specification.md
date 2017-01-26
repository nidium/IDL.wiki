Nidium WebIDL spec
==================

> Status: first draft
  Date: 2016-12-22

This document defines the adaptation to the WebIDL spec as that is (going to be)
used in nidium.

# Specificion

The current WebIDL ([Editor’s Draft, 25 January 2017](https://heycam.github.io/webidl/)) from the W3C will be used as a guide line.

## Deviations

Any deviation of the specification will be documented
The deviations so far are

* None

## Extended attributes

The specification forsees the use of extended attributes. For a good traceablity and understanding it is essential that these attributes are documented thoroughly. For each attribute the following entries are needed:

* Name.
* Usage on 'Interface', 'Operation', 'Method', ...
* The allowed values.
* Default value: (what happens what this attribute is not set).
* A reference to the documentation or the 'JSXXX' class where this is used in practise.
* Minimal one example of the IDL code and how this will be transformed into cpp code and its usage in JS code.
  It must be clear from the examples what happens when this attribute is set to a certain value or is not set at all.
  In some situation it is wise to present a relavant piece of template code as well.

Any extended attributes that are used will be documented in the following Pages:

