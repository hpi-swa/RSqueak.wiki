# Fixes

```smalltalk
BalloonEngineSimulation>>loadPointShortAt: index from: intArray
    "Load the short value from the given index in intArray"

    | long |
    long := intArray at: index // 2.
    long isPoint
        ifTrue: [^ (index bitAnd: 1) = 0
            ifTrue: [ long x ]
            ifFalse: [ long y]].
    ^ ((index bitAnd: 1) = 0
        ifTrue:[interpreterProxy halfWordHighInLong32: long]
        ifFalse:[interpreterProxy halfWordLowInLong32: long])
        signedIntFromShort
```

# Primitive Simulation

```smalltalk
BalloonEngine>>simulatePrimitive: aString args: args
    | proxy bb |
    "simulate primitives in RSqueak"
    ^ Smalltalk at: #BalloonEngineSimulation ifPresent: [:be |
        proxy := InterpreterProxy new.
        proxy synthesizeStackFor: self with: args.
        bb := be simulatorClass new.
        bb setInterpreter: proxy.
        bb initialiseModule.
        "rendering state is loaded in the primitive implementations"
        bb perform: aString asSymbol.
        ^ proxy stackValue: 0]

BitBlt>>simulatePrimitive: aString args: args
	"simulate primitives in RSqueak"
	aString = 'primitiveCopyBits' ifTrue: [ ^self copyBitsSimulated ].
	aString = 'primitiveWarpBits' ifTrue: [ ^self warpBitsSimulated: (args at: 1) sourceMap: (args at: 2) ].
	^InterpreterProxy new primitiveFailFor: 255.

SmalltalkImage>>simulatePrimitive: aPrimitive args: args
	"simulate primitives in RSqueak"
	"IMAGE_NAME"
	aPrimitive = 121 ifTrue: [ ^self getSystemAttribute: 1].
	^InterpreterProxy new metaPrimFailed: 255.

SmalltalkImage>>simulatePrimitive: aPrimitive args: args
    "simulate primitives in RSqueak"
    "SNAPSHOT"
    aPrimitive = 97 ifTrue: [ ^SystemTracer2 writeImage: Smalltalk imageName ].
    "SNAPSHOT_EMBEDDED"
    aPrimitive = 247 ifTrue: [ ^ SystemTracer2 writeImage: Smalltalk imageName. "TODO: WHAT'S THE DIFFERENCE TO 97?" ].
    ^InterpreterProxy new primitiveFailFor: 255.
```