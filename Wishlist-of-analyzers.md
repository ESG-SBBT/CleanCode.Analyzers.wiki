# Naming
## Meaningful distinctions
**Goals:**
**Preconditions:**

**Description:**
Names differing only in a small part often force a double take or are hard to distinguish.

**Examples:**
* a1, a2, a3
* XYZControllerForOrderProcessing, XYZControllerForCustomerProcessing
* Product, ProductInfo, ProductData

## Function-name length
The bigger the scope, the shorter the name

## Variable- name length
The bigger the scope, the longer the name
One letter variables only allowed e.g. in loops

## No hungarian notation
Detect type encodings in names (nameString, sName, counterInt, iCounter)

## no prefixes
m_

## Predicates
Properties and functions returning booleans should be named as attributes (prefixed e.g. with is..., should...)

# Functions
## Line length
** 2-4 lines (exception: Fluent APIs?)

## Braceless if/while/for
** Content of loops etc. should be one line (e.g. method call)

## Switch only once
** every switch (or if-else) must only exist once

## no boolean arguments

## max argument count

## Prefer local functions
**Goals:** 
* Follow Stepdown Rule of functions
* Limit visibility of functions

**Preconditions:**
* Class with at least 2 public/protected methods

**Description:** 
When a private method is used by only one public/protected method a local function should be used

# Comments
## No comments

# Formatting

# Objects and Data structures
## Factory methods and private constructors instead of overloaded constructors
## Law of Demeter (only for objects, not data structures)
## Either public methods and private fields or vice versa

# Error handling

# Boundaries

# Unit tests

# Classes

# Systems

# Ermergence

# Concurrency