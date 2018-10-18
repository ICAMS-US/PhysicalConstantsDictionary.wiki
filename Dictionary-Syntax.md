The Physical Constants Dictionary (PCD) is codified in [YAML 1.2](http://yaml.org/spec/1.2/spec.html).

The content of such YAML file must comply with the current syntax rules:

* A PCD is a YAML node of kind [mappings](http://yaml.org/spec/1.2/spec.html#mapping//), _i.e._ an unordered set of `key: value` node _pairs_, with the unique key name `physical_constants_dictionary`

* The _value_ associated to the `physical_constants_dictionary` key consists of the following YAML mapping nodes:

  * `version_number`   (_optional_) 
    
    the dictionary version, as in the standard GNU scheme: _major_._minor_._revision_

  * `institution`   (_optional_) 
    
    the name of the institution responsible for the dictionary

  * `description`   (_optional_) 
    
    a short description of the dictionary file

  * `contact`   (_optional_) 
    
    the email address of the designed POC for this file

  * `set` (_mandatory_)

    Internally consistent physical constants sets are included as YAML [block sequences](http://yaml.org/spec/1.2/spec.html#style/block/sequence) of mappings. A physical constant _set_ is codified as a YAML _mapping_ node, with the set name as the main key. Each set must begin with a _hyphen_ (-), separated by space from the set name (key). The value associated to a set `key` includes the following mapping nodes:
    * `description` (_mandatory_)
      A brief description of the constants set
    * `citation` (_mandatory_)
      Literature references associated with the set
    * `entries`
      This node includes the actual dictionary entries for each physical constant included in the set. Entries are also organized as block sequences of mapping nodes, and must begin with a _hyphen_ (-). A physical constant entry can be defined as shown in the example below:
      ```
          - name: standard_acceleration_of_gravity
            value: 9.80665
            units: m s-2
            prec: double
            type: strict
            uncertainty: exact
            description: "
              Nominal acceleration of an object in a vacuum at sea level at a
              geodetic latitude of 45 degrees.
            "
      ```
      The name of each key and its associated value are listed below:
      * `name`: physical constant's _standard name_
      * `value`: physical constant's numerical value
      * `units`: physical constant's units
      * `prec`: `single` (4 bytes) or `double` (8 bytes) indicate the parameter's _kind_ in Fortran
      * `uncertainty`: the constant's absolute uncertainty (a number, or `exact`) (_optional_)
      * `relative_uncertainty`: the constant's relative uncertainty (a number, or `exact`) (_optional_)
      * `description`: a detailed description of the physical constant, with additional references if necessary.