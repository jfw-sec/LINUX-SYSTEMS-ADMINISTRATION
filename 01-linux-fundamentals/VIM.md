- VIM Is an alternative text-editor in linux in addition to NANO.
- To edit a file in it / launch it, we use the command:
```
vim testfile
```
- Inside there are two modes , **insert** and **normal** mode.

***NAVIGATION***
- To go into insert mode from normal we use **i**.
- To go back to normal mode after inserting your text you press **ESC** twice or more.
- Also in normal mode you can navigate with **h,j and k**.

***DELETING & UNDOING***
- To delete a line or lines you indicate number if lines you want deleted then **dd**;
```
3dd     #3 lines will be deleted
```
- To undo any changes **u** is used.

***SAVING & EXITING***
- To save changes and exit VIM we use:
```
:wq
```

- To exit without saving anything:
```
:q!
```
