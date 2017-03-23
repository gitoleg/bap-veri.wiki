# Description
There are some graphs, describing verification of instruction lifting in different aspects.
1. **Summary** is just a most representative graph, describing successful and error cases.
2. **Error structure** adds some granularity to errors description. There are three kinds of errors that we are
able to distinguish during instruction lifting. First of all it is a `disassemble error`, that means that disassembler doesn't know what to do with a given sequence of bytes. Next kind is a `completeness semantic error`, that relates to instructions, that aren't known for lifter. And 
the last one, `soundness semantic error` relates to instructions whose semantic is wrong in lifter.
3. **Total numbers** graphs show a number of instruction for every particular case.
4. **Binary/Library code ratio** is a very interesting statistic that describes a ratio of code in 
each binary, which part is inside a binary and which is in libraries.
5. **Statistics** show a different statistics for binaries, the most interesting are `false negative` 
and `statistic power`. First one describes a ratio of lost code, that actually could be reached in binary, but was lost on disassembling stage. And second one describes a ratio of new code in each binary, i.e. a code that provided by binary itself.



# Arm
## Summary
[[https://github.com/gitoleg/bil-verification/blob/graphs/graph/arm/armv7:_summary.png]]

## Errors structure
[[https://github.com/gitoleg/bil-verification/blob/graphs/graph/arm/armv7:_errors_structure.png]]

## Total numbers
[[https://github.com/gitoleg/bil-verification/blob/graphs/graph/arm/armv7:_total_numbers.png]]

## Binary/library code ratio
[[https://github.com/gitoleg/bil-verification/blob/graphs/graph/arm/armv7:_binary_library_code_ratio.png]]

## Statistics
[[https://github.com/gitoleg/bil-verification/blob/graphs/graph/arm/armv7:_statistics.png]]

# x86_64
## Summary
[[https://github.com/gitoleg/bil-verification/blob/graphs/graph/x86_64/x86_64:_summary.png]]

## Errors structure
[[https://github.com/gitoleg/bil-verification/blob/graphs/graph/x86_64/x86_64:_errors_structure.png]]

## Total numbers
[[https://github.com/gitoleg/bil-verification/blob/graphs/graph/x86_64/x86_64:_total_numbers.png]]

## Binary/library code ratio
[[https://github.com/gitoleg/bil-verification/blob/graphs/graph/x86_64/x86_64:_binary_library_code_ratio.png]]

## Statistics
[[https://github.com/gitoleg/bil-verification/blob/graphs/graph/x86_64/x86_64:_statistics.png]]
