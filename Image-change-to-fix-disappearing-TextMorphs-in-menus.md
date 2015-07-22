Should not be necessary any more after the primitive simulation merge.

In `BitBlt>>copyBits` comment out those lines:

	self clipRange ifTrue:[self roundVariables. ^self copyBitsAgain].

	...
	self roundVariables.

near the end of the method.