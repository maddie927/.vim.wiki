modes
---------------------------------------
```
normal  : for motion and commands (:)
insert  : input only (don't use arrow keys here!)
visual  : for selecting blocks of text for copy/delete/transform/search

i       : enter insert mode
v       : enter visual mode
esc     : leave insert or visual mode (back to normal mode)

:e file : open a file named file
:w      : write current file
:q      : close stuff
:qa     : close everything
:q!     : close without unsaved changes check
:qa!     : close everything without unsaved changes check
```


motion
---------------------------------------
```
hjkl    : simple motion
w e b   : word motion
W E B   : non-whitespace motion
f F t T : find, reverse find, till, reverse till
{ }     : paragraph motion
%       : jump to matching ( { [ ] } )
/       : search
*       : search word under cursor
n N     : next/prev search result
0       : beginning of line
$       : end of line
gg      : beginning of file
G       : end of file
:15     : goto line 15
<C-o>   : back (significant cursor locations)
<C-i>   : forward
```


editing
---------------------------------------
```
i       : insert before cursor
a       : insert after cursor
I       : insert at beginning of non-whitespace on line
A       : insert at end of line
o       : insert new line below current line
O       : insert new line above current line
s       : x + i
c       : change.. depends on mode
d       : delete.. depends on mode
dd      : delete line
cw      : delete word and enter insert mode
ci(     : change (delete then enter insert mode) inside closest ( )
ca(     : change around closest ( )
di{     : delete inside nearest { }
va[     : enter visual mode and select around nearest [ ]
ci"     : change the contents of a string
da"     : delete a string (and paste it somewhere else!)
```


copy/paste
---------------------------------------
```
y       : yank (copy).. depends on mode
yy      : yank line
p       : paste after cursor
P       : paste before cursor
"ny     : yank into register n
"4p     : paste from historical register 4
"*      : clipboard register
d       : yank and delete
c       : yank and delete and enter insert mode
:reg    : show register contents
yip     : yank word under cursor
viwp    : replace word currently under cursor with word in buffer
```


repeating
---------------------------------------
```
5x      : delete 5 characters
5w      : skip 5 words
5dd     :
```


macros
---------------------------------------
```
q_      : _ is any letter to bind the macro to
@_      : perform the macro stored in the letter _
@@      : repeat the last macro used
1000@@  : perform the last macro used 1000 times!
```