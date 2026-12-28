Drop-system-re-design.md

The dropdown system we have devised has turned out to be too complicated. I have a concept/design for a more manageable system. Drops need to be contained within a chapter.mdx file. We should base it on the concept of 

```
A sentence [with a note](#note-1).

...

##### A sentence to be inserted into the document.
```

converting into...

```
A sentence <a href="#drop-1">with a note</a>.

<span id="drop-1"> A sentence to be inserted into the document.</span>
```

This way, drops can be contained and more easily read and maintained by the author. Since the section title of the book never use anything other than `#`,`##`, or `###` we can reserve `####` and use `#####` for the drop system. Alternately, I would be satisfied with introducing a new syntax into markdown such as

```
A sentence [with a note][^drop-1].

...

[^drop-1]: A sentence to be inserted into the document.
```

I don't know if the current markdown converter can handle this, but I would be willing to examine an extension to the current converter. Which seems the simpler solution?