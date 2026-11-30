## Flickering file path in the Codex PDF preview on Windows

The flicker appears in the path label at the top left of the built-in PDF preview, directly below the file tabs. With the same PDF open and the window stationary, the label repeatedly switches between these two layouts (example path):

```text
project / output / pdf / example.pdf
… / project / output / pdf / example.pdf
```

When `… /` appears, it pushes the folder names and filename to the right. When it disappears, they shift back to the left. All the same folders remain visible in both states. I counted 117 switches in a 3.75-second recording while the PDF page stayed still.

I tested a proposed fix in the layout calculation: show the leading ellipsis only if the final layout actually omits a path segment. The regression test passed in isolation. [Test results and proposed fix on the Codex issue](https://github.com/openai/codex/issues/62751#issuecomment-7284746864)
