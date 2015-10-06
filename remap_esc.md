# Remapping the \<esc\> key

Unlike most default key mappings of vim's normal mode, the \<esc\> key is hard to reach despite being used frequently in text editing. The reason behind this is that the original keyboard for which Vi was created had its \<esc\> key in the location of the current qwerty keyboard's \<tab\> key.

For those who are unhappy about their fingers having to leave the home row for the \<esc\> key, the following are recommendations on remapping (or other alternatives) provided below:

## Identical Normal-Visual Mode Remapping

``` viml
inoremap jj <esc>
```
or
``` viml
inoremap jk <esc>
```

The above examples are among the common \<esc\> remappings for Vim. Main reasons include the fact that both j and k are in the home row and are thus fast and easy to type and that key combinations jj and jk are rarely used in insert mode. The issue with such key mapping however, arises for those who like to unify normal mode and visual mode key mappings whenever possible.

``` viml
inoremap jj <esc>
vnoremap jj <esc>
```
or
``` viml
inoremap jk <esc>
vnoremap jk <esc>
```

Although this setting looks decent, it has critical problems. When in visual mode, it is common to highlight additional lines quickly by pressing jj or going back up a line by pressing jk. All such actions will return your Vim mode to normal, disabling all the highlighting you have done until then.

``` viml
inoremap ;; <esc>
vnoremap ;; <esc>
```

The above is one of my favorite remappings of the \<esc\> key in normal and visual mode. The double semicolon is extremely fast/easy to use and this mapping does not have the aforementioned issue. However, if you code in any language that uses semicolons to end a statement, then you are in trouble. I had this setting for myself when I worked as a backend web engineer at Rainist, an amazing fin-tech company in South Korea. I had no issues with this mapping because my main language of development was Python! Once I was re-exposed to other languages, I had to let go of this favorite mapping of mine.

## Different Normal-Visual Mode Remapping

``` viml
inoremap jj <esc>
vnoremap ;; <esc>
```

Some people have less or no issues with using different mappings to exit the mode they are in. In this case, a mapping like the example above is a great choice.

## Alternative : No Remapping at All

There was once a time when I was fond of the light that lit on my caps lock key whenever it was toggled. Such times are long gone. The following alternative requires an essential configuration with your keyboard: remapping the caps lock key to another ctrl key. This can be done following different instructions based on respective operating systems. Details on how the caps-lock-to-ctrl configuration helps use Vim in general will be explained in the future.

```
ctrl + [
```

The above mapping is another built-in command equivalent to typing <esc>. Since the caps lock key is now a ctrl key, pressing caps lock and [ together is a relatively casual finger movement.

## Totally Up to You

All the tips explained above are part of my experience remapping \<esc\>, trying to find the most efficient way to escape in normal and visual modes. There is no penicillin to this issue. Whatever works for you is what is best, as with ALL customizations.