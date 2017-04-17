Welcome to the learnangularjs2 wiki!

# Key Notes 

Namespace is always a problem in JavaScript. Modules in JavaScript project helps code organization. 

ES 2015 a file is a module and a module is a file. Just create file and do some coding, that's it. Angular 2 leverage ES 2015 modules. 

But there are Angular module too. 

## ES 2015 Modules

"Person.ts"


`    export class Person{`
    
`    }`

1. Consider you created a file named Person.ts
2. In that file export Person class then the file becomes a module.
3. Now since the class is exported, we can import this class from any other module by importing it.

"Person-list.ts"

`    import { Person } from `
`    './person'`

## Angular Modules
