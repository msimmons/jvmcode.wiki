```
package
import
classDecl
{ open scope
fieldDecl: 
   mods * type * ident (,ident) * (; or = * expression)

assignment:
   ident * = * expression

methodInvoke
   ident * ( * params * )

classDecl
methodDecl
   mods * opt(type) * ident * ( * params * )

return * expression
throw * expression

} close scope
```
