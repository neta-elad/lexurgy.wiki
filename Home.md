Lexurgy (without recursion bounds) is Turing-complete:
A brainfuck implementation in Lexurgy.

```
Feature cell(*rg, hd, pc)
Feature depth(d0, d1, d2, d3, d4, d5, d6, d7, d8, d9)
Feature bracketType(open, close)

Symbol \[ [open]
Symbol \] [close]

Diacritic ⁰ [d0] (floating)
Diacritic ¹ [d1] (floating)
Diacritic ² [d2] (floating)


Diacritic ' [pc] (floating)
Diacritic " [hd] (floating)

Class zero {\0}
Class nonzero {\1, \2, \3, \4, \5, \6, \7, \8, \9, a, b, c, d, e, f}
Class digit {@zero, @nonzero}
Class next {@nonzero, @zero}

Class nonloop {\-, \+, \>, \<, \.}
Class loop {\[, \]}
Class command {@nonloop, @loop}

Class open {\[}
Class close {\]}

apply-depth:
 @loop => [d0]
Then:
 [open d0] => [d1] / [open d0] (!@close)* _
Then:
 [close d0] => [d1] / [open d1] (!@close)* _
Then:
 [open d1] => [d2] / [open d1] (!@close)* _
Then:
 [close d1] => [d2] / [open d2] (!@close)* _

format-program:
 * * => 0" \| / $ _ // _ ([])* \|
 Then: * => \| / _ $ // \| _


initial-head:
 @digit => [hd] / $ _

initial-pc:
 @command => [pc] / \| _

interpret propagate:
 unchanged
Then: (
 unchanged
 Else: (
  @digit&[hd] => @next / _ ([])* \+' 
 )
 Else: (
  @next&[hd] => @digit / _ ([])* \-' 
 )
 Else: (
  @digit&[hd] @digit => [rg] [hd] / _ ([])* \>'
 )
 Else: (
  @digit&[hd] * => [rg] 0" / _ \| ([])* \>'
 )
 Else: (
  @digit @digit&[hd] => [hd] [rg] / _ ([])* \<'
 )
 Else: (
  * @digit&[hd] => 0" [rg] / $ _ ([])* \<'
 )
 Else: (
  * => $1 / [hd]$1 ([rg])* \.' ([rg])* _ $
  Then: [hd] => [rg] / \| ([!hd])* \| ([rg])* _
 )
)
Then: (
 unchanged
 Else: (
  [open pc] @command => [rg] [pc] / @nonzero&[hd] ([])* _
 )
 Else: (
  [close pc] @command => [rg] [pc] // @nonzero&[hd] ([])* _
 )
 Else: (
  [open pc $depth] (@command)* [close $depth] @command  => [rg] [] [] [pc] / @zero&[hd] ([])* _
 )
 Else: (
  [open $depth] (@command)* [close pc $depth] => [pc] [] [rg] / @nonzero&[hd] ([])* _
 )
 Else: (
  @nonloop&[pc] @command => [rg] [pc]
 )
 Else: (
  @nonloop&[pc] => [rg] / _ \|
 )
)

clear:
 [] => * / _ ([])* \|
 Then: \| => *

# Calculate 3 * 5 and print
# +++[<+++++>-]<.
```