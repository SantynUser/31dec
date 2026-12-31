# 31dec

# 31dec

Comparison table
Criterion        - Inheritance               - Composition                   - Aggregation
Relationship     | is-a                      | part-of (owns)                | has-a (uses)
Java syntax      | extends                   | private final field           | field + setter/constructor
Lifetime         | same class hierarchy      | part dies with the whole      | objects exist separately
Coupling         | tight                     | strong                        | weak 
Multiple in Java | no                        | yes                           | yes
Example          | Student extends Person    | Car has an Engine             | Car has a Driver


inheritance when one class really is a more specific version of another
composition when an object owns its part and can't work without it
aggregation when objects just use each other and can live on their own
