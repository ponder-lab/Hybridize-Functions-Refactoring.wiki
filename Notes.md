It could be in:
- `com.ibm.wala.cast.python.parser.PythonModuleParser.makeVisitor(...).new CAstVisitor() {...}.visitImportFrom(ImportFrom)`
    - Something ain't quite right with the matching.
    - How do the local modules get populated?
- `com.ibm.wala.cast.python.ir.PythonCAstToIRTranslator.leaveVar(CAstNode, WalkContext, CAstVisitor<WalkContext>)`
    - Search for "importTree2"

My feeling is that this will be the same as last week? Just alter the PA. As you can see, `importTree2` is pointing to the script file in the PA. Does it matter how the IR looks?
