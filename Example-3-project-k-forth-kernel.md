Project-k is a very simple Virtual Machine that implemented first in Javascript with a 18.8k source code in one file "jeforth.js". Recent Machine-Learning and AI things are all in python, that I have ported project-k to python. With a lot of comments, it is still only 19.9k, named "projectk.py".

I will rename jeforth.js to be projectk.js because the VM itself is of general purpose. It has only two words, 'code' and 'end-code' and a few functions e.g. tick(), pop(), push(), comma(), tos(), .. etc. Although they are FORTH friendly, but is still too few or too raw to be called a FORTH system.

Play with proect-k, as a python module, is fun. Before I finish the introduction for projectk.py, please play with the existing JavaScript version, in this example, run with Node.js : https://github.com/hcchengithub/project-k/wiki/Play-with-the-Forth-kernel-on-node.js. Try same examples on python with projectk.py module should work as well.




 