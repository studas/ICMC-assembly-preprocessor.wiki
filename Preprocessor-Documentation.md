# The Problem with ICMC Assembly
Because the assembly is based on a RISC architecture, there are many userful instructions not present in other processors that make writing code more difficult. Notably, the lack of comparisions between registers and constants or registers and memory values, as well as the way colorful string variables are created, creates an unneded difficulty during the development of projects. Because of that, and to make code more readable, the ICMC assembly preprocessor was created.

# How to Use the Preprocessor
As the preprocessor is a simple python script, python 3 is necessary, however no modules need to be installed with it. The usage is 
```
preprocessor.py <charmap.json> <input.asm> <output.asm>
```
Where the charmap.json defines the name to ascii mapping (for instance, to use "questionmark" as a definiton for colors), as well as the color names avaiable (there is an example in res/), input.asm is the file that needs to be preprocessed, and output.asm is the output file (Note that there should be a single input and a single output, this was made because the ICMC assembler does not support more than one file as well).

## Description of All Capabilities
The ICMC assembly preprocessor has two main capabilites, both used for constant values and character manipulation envisioning readability and more compile-time processing, rather than run-time workarounds.

### Defines
Definitions work almost the same way as in C: a line should be started with a #define, followed by a definition name and a value. The name should follow the regular expression  [a-zA-Z0-9_]+, meaning any combination of letters and numbers with underscores. The value follows the same regex, including '#' because of constant numeric values in the assembly language means that the space character is not valid.

The defines shoud be used inside the code using the definiton name precedded by a '$'.

#### Pre-Made Definitions
some defines

### 'Macros'
### The eval 'macro'