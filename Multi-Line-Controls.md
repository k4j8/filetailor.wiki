# Advanced: Multi-Line Control

In addition to single-line controls described in the README, a block of code can be controlled to specific devices using multi-line cntrols. To use a multi-line control, place the code to be controlled between two tags.
<pre><code class="text"><i>COMMENT_SYM</i><b>{begin filetailor</b> <i>DEVICES</i>...<b>}</b>
(Code being controlled)
<i>COMMENT_SYM</i><b>{end filetailor</b> <i>DEVICES</i>...<b>}</b></code></pre>
Note: multi-line comment symbols such as `/*` and `*/` from C are not supported. Multi-line comments are implented as multiple single-line comments.

## Example: multi-line control
How the code should be written on `device1` or `device2`:
```bash
#{begin filetailor device1 device2}
export $ABC="/home/folder1/abc"
export $ABC="/home/folder1/abc"
#{end filetailor device1 device2}
```

How the code would look on any other device:
```bash
#{begin filetailor device1 device2}
# export $ABC="/home/folder1/abc"
# export $ABC="/home/folder1/abc"
#{end filetailor device1 device2}
```
