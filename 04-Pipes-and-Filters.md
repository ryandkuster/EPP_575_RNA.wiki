## Questions 

1. How can I combine existing commands to produce a desired output?
2. How can I show only part of the output?

## Objectives

1. Explain the advantage of linking commands with pipes and filters.
2. Combine sequences of commands to get new output
3. Redirect a command’s output to a file.
4. Explain what usually happens if a program or pipeline isn’t given any input to process.

Okay so let's begin, we will start with directory - 
```
shell-lesson-data/exercise-data/alkanes 
```
Let's list the files here -
```
ls
```
Next, let's run an example command -
```
wc ethane.pdb
```
Output -
```
      12      84     622 ethane.pdb
```
`wc` is the 'word count' command - It counts the number of lines, words, and characters in files (returning the values in that order from left to right).

If we run the command `wc *.pdb`, the `*` in `*.pdb` matches zero or more characters, so the shell turns `*.pdb` into a list of all `.pdb` files in the current directory:
```
wc *.pdb
```
Output -
```
20  156  1158  cubane.pdb
  12  84   622   ethane.pdb
   9  57   422   methane.pdb
  30  246  1828  octane.pdb
  21  165  1226  pentane.pdb
  15  111  825   propane.pdb
 107  819  6081  total
```
Note that `wc *.pdb` also shows the total number of all lines in the last line of the output.

If we run `wc -l` instead of just `wc`, the output shows only the number of lines per file:
```
wc -l *.pdb
```
Output -
```
20  cubane.pdb
  12  ethane.pdb
   9  methane.pdb
  30  octane.pdb
  21  pentane.pdb
  15  propane.pdb
 107  total
```
The `-m` and `-w` options can also be used with the wc command to show only the number of characters or the number of words, respectively.

