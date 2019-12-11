Here is a simple example of DudeGl gem usage:

```
require 'dudegl'

object = { name: "TestObject",
  :methods=>
   [{ name: :initialize, args: 3, length: 2, conditions: 0 },
    { name: :check, args: 0, length: 6, conditions: 2 },
    { name: :update, args: 6, length: 9, conditions: 0 }] }

dude = DudeGl.new(object)

# folder image must exist in a script directory
dude.save_to_svg 'example'
```