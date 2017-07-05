## CHANGELOG:

### v1.0 (in development)
 * support interop with other Truffle languages
 * support program arguments
 * support goto and labels
 * support including a unit in another unit
 * support portion of graph unit
 * support portion of strings unit
 * reimplement file types, eof and eol are now supported
 * support exit function
 * support double quotes in strings
 * support reading from range types
 * support subroutine forwarding in unit's implementation part

### v0.10 (02. 04. 2017)
 * support record type (except the variant part) and with statement
 * support pointers
 * support almost all required bultin subroutines
 * support program subroutines
 * implement heap

### v0.9 (08. 03. 2017)
 * support reference passing
 * support sets and set operations
 * support all subrange types (not only integers)
 * support all subrange types in for loop
 * add some missing operators (in development)
 * separate parser for wirth's standard and TP standard
 * support -std option
 * support Wirth's type of definition block only
 * bugfixes

### v0.85
 * big internal update - created custom lexical tables and type descriptors instead of using Truffle's FrameDescriptor
 * support Type statement
 * support '' in string

### v0.8
 * support readln
 * support global variables
 * support multidimensional arrays
 * support nested subroutines
 * support constants (except for custom types)
 * support random + randomize
 * support subroutine forwarding
 * support assigning array to array
 * enums are now stored as objects in frame descriptors
 * break now throws ControlFlowException (instead of PascalRuntimeException) so Graal doesn't deoptimize the code
 * unit tests now use assertEquals instead of assertTrue

### v0.7
 * support arrays
 * support enums
 * added JUnit tests
 * support not statement
 * else vetva v case
 * private/public methods in units
 * support parameterless subroutine calls without parenthesses
 * make for loop execute limiting expression only once
 * added args4j library
 * -I option syntax changed to gcc-like