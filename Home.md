Welcome to the desh wiki!

Language grammar draft:
```
root:
	expression block
		| OR list (expressions)
			(item)
				| AND mapping (expressions)
		| AND mapping (expressions)
			(key-val pairs except last one)
				(pair)
					| (anyIsTrue pair)
						(key)
							| anyIsTrue (keyword)
						(val)
							| expression block
					| (normal pair)
						(key)
							| property
						(val)
							| value 											#equals operator to the property
							| operator list									#suggestion: the list is OR, but the mapping is AND
								(item)
									| operator mapping 
										(key)
											| operator name 						#like equals, containsAny, matchesRegex, isBetween, etc.
										(val)
											| argument object 					#passed to the operator with the subject record. Can be a string, list of strings, etc.
							| value list
								(item)
									| OR list of objects						# triggered if any of the objects equals the property
										expression block
									| object
										expression block
			(last key-val pair):
				(key)
					| decide (keyword)
				(val)
					| object (returned)
```
