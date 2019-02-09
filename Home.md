Welcome to the desh wiki!

Language grammar draft:
```
property which is a function with multiple arguments
object: which value types can it have?
# TODO: specify it is a mapping
supporing values other than string (value of a property and value to compare to)?
width,height?: case

root:
	expression_block
		| decision (string)
		| OR_list
			(item)
				| AND mapping (expressions)
		| AND mapping (expressions)
			(key-val pairs except last one)
				(pair)
					| (anyIsTrue pair)
						(key)
							| anyIsTrue (keyword)
						(val)
							| OR_list of AND mapping (expressions)
					| (normal pair)
						(key)
							| property !string
						(val)
							| value									#equals operator to the property
								| string							# color: green
								| list of strings					# color: [green, black]
							| value_expression_tree					# EX_CAT_VET
								| (single-pair)
									(key)
										| value
									(val)
										| expression_block
							| OR_list of value_expression_tree							# 
								(item)
									| value_expression_tree
							| operator										# arguments: only subject record or additional operators
								| operator name								# unary operator	
								| operator mapping (multiple pairs denoting AND logic)
									(key-val pairs except last one)
										(pair)
											| (operator pair)
												(key)
													| operator name 						#like equals, containsAny, matchesRegex, isBetween, etc.
												(val)
													| null, ~, !!null or just empty (YAML keyword)	# for the case of unary operators - since we must provide value for the mapping. Perhaps device a better keyword
													| (argument) string 					#passed to the operator with the subject record. Can be a string, list of strings, etc.
											| (expression_evaluation_pair)
												(key)
													| then (keyword)
												(value)
													| expression_block
											| (decision_pair)
							| operator list									#suggestion: the list is OR, but the mapping is AND
								(item)
									| operator
			(last key-val pair):
				(THEN PAIR TODO DESCRIBE)
				(decision_pair)
					(key)
						| decide (keyword)
					(val)
						| object (returned) # can be a string, mapping, list or nested object
						
						
should we allow 
	this:
		articleType:
			wallDecor:
				width: 300
				template: Happiness
	or only this:
		articleType:
			- wallDecor:
				width: 300
				template: Happiness
	and only this:
		articleType: wallDecor
		width: 300
		template: Happiness

Should we allow:
	- between: [5,10]
	  then: DECISION #instead of decide: DECISION
						
backlog support:
	first_name:
		- length:
			- 5: five character first name
			- 7: seven character first name
	first_name:
		- count: 
			[A]:
				- 3: triple-A first name
			[OAUIE]:
				- 5: five vowel first name
				- 7: seven vowel first name
```
