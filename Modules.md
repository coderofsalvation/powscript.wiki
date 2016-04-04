* include external scripts during **compiletime** using `require`
* include exetrnal scripts during **runtime** using `source`

####  /myapp.pow

    require 'mod/mymod.pow'
    require 'mod/foo.bash'

    mymodfunc
    bar

#### /mod/mymod.pow

    mymodfunc()
      echo "hi im a powscript module!"

#### /mod/foo.bash

    function bar(){
      echo "hi im a bash module"
    }

# Bundle all modules

just run `powscript --compile myapp.pow > all-in-one.bash`
