### What is this thing designed for ?
The `FSensor` class consists of fast preforming traces object oriented
instances that are designed to be `@persist`and initialized in expression
`first() || dupefinished()`. That way you create the tracer instance once
and you can use it as many times you need, without creating a new one.

### How to create an instance then ?
You can create local trace sensor object by attaching it to a base entity. When sampled
locally, it will use this attachment entity to orient its direction and length in pure Lua.
You can also call the class constructor without an entity to make it world-space based.

### Do you have an example by any chance ?
The internal type of the class is `xfs` and internal expression type `fsensor`, so to create 
a tracer sensor instance you can take a [look at the example](https://github.com/dvdvideo1234/ControlSystemsE2/blob/master/data/Expression2/e2_code_test_fsensor.txt).

### Can you show me the methods of the class ?
The description of the API is provided in the table below.

