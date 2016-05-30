# UASM EBNF
The syntax of UASM language is written using EBNF notation.

## Structure of an ASM
An 
```ANTLR
Asm ::= ( 'asm' | 'asmmodule' ) Id Header Body
```
```ANTLR
Header ::= UseDirective* ImportDirective* ExportDirective*
UseDirective ::= 'use' Id 
ImportDirective ::= 'import' Id ( '(' ( IdDomain | IdFunction | IdRule ) ( ',' ( IdDomain | IdFunction | IdRule ) )* ')' )?
ExportDirective ::= 'export' Id ( '(' ( IdDomain | IdFunction | IdRule ) ( ',' ( IdDomain | IdFunction | IdRule ) )* ')' | '*')?`

Body ::= Definition* ('exec' IdRule)? 
Definition ::= TypeDefinition | FunctionDefinition | RuleDefinition
```
