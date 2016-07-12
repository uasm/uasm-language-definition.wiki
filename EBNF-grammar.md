# UASM EBNF
The syntax of UASM language is written using EBNF notation. 
Note that, to write an ASM model of a system, the file containing the ASM spec must contain a single ASM structure definition and take the `.uasm` extension (e.g. MyUASMModel.uasm).

## Structure of an ASM
An ASM model is structured into three sections: an `Id`, an `Header` and a `Body`. 
```ANTLR
Asm ::= ( 'asm' | 'asmmodule' ) Id Header Body
```
The keyword `'asm'` identfies that the file contains an ASM, while the keyword `'asmmodule'` identifies that the file contains an ASM module.
`Id` is the name of the ASM. Convention: the name of the asm/asmmodule should be the same as the filename, but this is not forced by the parser.


```ANTLR
Header ::= UseDirective* ImportDirective* ExportDirective*
UseDirective ::= 'use' Id 
ImportDirective ::= 'import' Id ( '(' ( IdDomain | IdFunction | IdRule ) ( ',' ( IdDomain | IdFunction | IdRule ) )* ')' )?
ExportDirective ::= 'export' Id ( '(' ( IdDomain | IdFunction | IdRule ) ( ',' ( IdDomain | IdFunction | IdRule ) )* ')' | '*')?
```
`UseDirective` is a comand specific to CoreASM for loading module (mainly to load plugins - not external ASM). `Id` is the name of the module.</p> 
`ImportDirective` imports (parts of) another ASM. `Id` is the name of the imported module, `IdDomain` is the name of imported domains from module, `IdFunction` is the name of imported function from module, `IdRule` is the name of imported rules from module.</p>
`ExportDirective` is something that can be selectively exported, if `*`: all is exported. `Id` is the name of the exported module, `IdDomain` is the name of exported domains from module, `IdFunction` is the name of exported function from module, `IdRule` is the name of exported rules from module.


```ANTLR
Body ::= Definition* ('exec' IdRule)? 
```
`IdRule` is the name of the first rule executed at each step of simulation. If the ASM has no main rule, as default, the ASM is started executing in parallel the agent programs.

```ANTLR
Definition ::= TypeDefinition | FunctionDefinition | RuleDefinition
```
`Definition` section contains `TypeDefinition`, `FunctionDefinition` and `RuleDefinition`.


```ANTLR
TypeDefinition ::= DomainDefinition | EnumerateDefinition
```
`TypeDefinition` contains the definition of user-named domains: <i>type-domains</i>  (`DomainDefinition`) and <i>enumerative domains</i> (`EnumerateDefinition`).


```ANTLR
DomainDefinition ::= 'domain' IdDomain ('of' DomainParameterDefinition)? InitialDomainDefinition?
```  
`IdDomain` is the name of the user-named domain. 'DomainParameterDefinition' identifies the structure of the elements of the declared domain. 'InitialDomainDefinition' is the initial set of values in the defined domain, elements can be imported from a possibly infinite reserve by means of extend rules.

```ANTLR
InitialDomainDefinition ::= 'initially' '{' Literal (',' Literal )* '}' 
```  

```ANTLR
EnumerateDefinition ::= 'enum' Id '=' '{' EnumTerm (',' EnumTerm )* '}'
```  


The terminals in UASM language are:
```ANTLR
Id ::= [_a-zA-Z]?[_a-zA-Z0-9]*
StringLiteral ::= '"' [^"]* '"'
CharLiteral ::= "'" [^'] "'"
NumberLiteral ::= [0-9]+('.'[0-9]+)?( ('E'|'e') ( '+' | '-' ) [0-9]+ )?
```