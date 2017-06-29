# Agenda

1. Ensuring the API is general-purpose
   > Proposal: the API should not be tied to a particular xml parser, or even to xml. We may wish to start by
     defining a low-level interface for accessing data from any hierarchical data structure, i.e. XML, JSON, HDF, etc.

     The low-level API would need to define an 'element' or 'node' class corresponding to each level in the hierarchy.
     Each node needs a way to access its node name, attributes, child nodes (including searching for child nodes by
     name or by attribute value), and text / data content.

     Caleb has some more specific proposals for that low-level API, will go over those in detail.

2. Establish some API design standards
   > Proposals: use camelCase names, Capitalize first letter of class names, lowercase first letter of method names,
     use prefix 'a_' for method arguments and 'm_' for class members

3. Initial API design should provide enough methods to open a GNDS file, find a desired reaction and extract
   the cross section.  Once we are happy with that, expand to other types of data.
     

# Meetings notes

## Attendees

## Assignments
