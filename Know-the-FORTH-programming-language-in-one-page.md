For a **programmable python debugger**, FORTH syntax is what I choose among all other shells and programming languages. Put aside to define a my-way for the purpose.

FORTH is the easiest programming language. 

Everything is a command in FORTH.

The number 1 is a command that dictates FORTH to push 1 onto its data stack as well as 2 and 3 and any number.

Whether the number is an integer or a float, single or double precision, or even a complex is up to the the host environment, for peforth that's python.

``` + ``` is a command too that dictates FORTH to pop two operands out of the data stack and ``` + ``` them and push the result back to the data stack. 

``` + ``` is a 'word' in FORTH. Anything in FORTH that is not a number is a 'word'.

The command line where you type in commands is TIB, terminal input buffer.

Some words get their operands from TIB instead of from the data stack. For example ``` ." hello world! " ``` prints "hello world!" where the word ``` ." ``` is of that kind that gets its operand from the TIB.

TIB can be given with an entire text file like *peforth.f* the source code that build up the entire peforth from its FORTH kernel *projectk.py* what provides only two beginning words ``` code ``` and ``` end-code ```. 

FORTH has two working stats, *interpret* stat and *compiling* stat. I believe that all my applications will be only in the interpret stat so you probably never need to know about the compiling stat. But it's easy! When we define a colon word like ``` : hi ." Hello World!" cr ; ``` between ``` : ``` and ``` ; ``` is in the compiling stat. Good to know that.

The FORTH programming language is the result of a set of words, same thing with different features, work together. In contrast to other languages, 'if', 'then' and 'else' are not reserved key words.

That's all of the FORTH programming language. What not covered above are words, words, and words. You can list them by the ``` words ``` command and view their help message and comments by ``` help <word name> ```, or just ``` help ``` to list them all, and see their details through ``` see <word name> ```. If you want to read a book, I recommend OLPC's [Forth Lessons](http://wiki.laptop.org/go/Forth_Lessons) or many other resources recommended there. If you find words mentioned in it are not existing in peforth then you can define them by yourself. No kidding, refer to *peforth.f* to see how to build an entire FORTH system from only two beginning words.

#### May the FORTH be with you!

H.C. Chen @ FigTaiwan<br>
hcchen5600@gmail.com<br>
Just undo it!<br>








