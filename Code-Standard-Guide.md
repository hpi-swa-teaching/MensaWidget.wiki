# # General Formatting Rules
- Finishing statements must not have a period at the end
- Always insert a line break after method names
- Add a line break after declaring temporary variables
- Avoid unnecessary parentheses

# Method Length
- Avoid excessively long methods (approximately 7 lines)
- Keep methods from becoming too wide

# IF Statement Guide
- Use square brackets without gaps
- after stating your condition do a line break followed by an indent and `ifCondition: [statement]`
- an exception is made if only one condition is tested and the following statement is short enough, e.g.  `condition ifTrue: [statement]`

# Return Statements
- Return should have a space between it and whatever it's returning
- No period at the end

# Conditional Returns
- When using conditional returns, place the return inside the IF statement

# Looping Guide
- if the statement is short enough, it can be written in one line, e.g. `collection do: [each | each do]`
- in case of multiple lines or a long statement, do a linebreak and indent after "|"

# Naming Conventions
- Method and variable names should be clear and meaningful
- Methods should indicate their purpose

# Class Comments
- Provide comments for classes to explain their purpose
- Explain variables with their class and meaning

# Cascades
- Use cascades whenever possible

# Accessors
- Utilize accessors when calling variables within the class, not the variables themselves

# Brackets
- brackets always open and close on the same line and without whitespace before and after the statement(s) they're guarding