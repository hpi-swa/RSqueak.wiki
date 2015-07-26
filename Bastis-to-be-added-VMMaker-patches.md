Most of the changes are already in VMMaker trunk.

# Not in VMMaker trunk (yet)

```smalltalk
SmalltalkImage>>simulatePrimitive: aPrimitive args: args 
	"simulate primitives in RSqueak"
	"SNAPSHOT or SNAPSHOT_EMBEDDED"
	(aPrimitive = 97 or: [aPrimitive = 247])
		ifTrue: [
			Smalltalk at: #SystemTracer2 ifPresent: [:st |
				^ [st writeImage: Smalltalk imageName]
					on: Exception do: [:e |
						"unfreeze the image! (although proceeding will cause a double-unfreeze)"
						Smalltalk processStartUpList: false.
						e signal]]].
	^ InterpreterProxy new primitiveFailFor: 255
```