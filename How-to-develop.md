The project needs some specific settings because it uses automatic source generation. This generation is done by java annotations. This tutorial shows how to enable this source generation.

**Using IntelliJ IDEA:**

1. Firstly, the annotation processing must be turned on: Settings -> _Build, Execution, Deployment -> Compiler -> Annotation Processors_. Check the Enable annotation processing checkbox.

1. The _Production sources directory_ shall be _src-gen_ and the _Store generated sources relative to_ shall be _Module content root_. This is the directory where the generated source files will be located. It may be different but then it will be needed to update the classpath to use that directory.

1. The processors are in the truffle-dsl-processor.jar and truffle-dsl-processor-internal.jar which are included in the /lib directory which shall be in the classpath. Therefore the IntelliJ is able to get the processors automatically when choosing _Obtain processors from project classpath_ radio button. 

1. Then it is needed to specify the names of the processors in the _Annotation Processors_ table below. These processors are:
_com.oracle.truffle.dsl.processor.InstrumentableProcessor_
_com.oracle.truffle.dsl.processor.InstrumentRegistrationProcessor_
_com.oracle.truffle.dsl.processor.interop.InteropDSLProcessor_
_com.oracle.truffle.dsl.processor.LanguageRegistrationProcessor_
_com.oracle.truffle.dsl.processor.TruffleProcessor_
_com.oracle.truffle.dsl.processor.verify.VerifyTruffleProcessor_
_com.oracle.truffle.object.dsl.processor.LayoutProcessor_

1. It may be needed to rebuild the project after these changes to generate the sources, however, afterwards, the InetlliJ will automatically update these generated files when needed.