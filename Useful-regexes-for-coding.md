### How to use this guide
Everything in the code blocks is a regular expression, most decent text editors are able to use regex in their searches.

Replace the regex proceding `=>` with what follows.

---

### Mapping

### Pesky var edits for the `something` var are all over my map
Replace `something` with the var that needs to be removed. You need to run both replacements to catch all cases.

#### For standard dmm format:
	\bsomething *= *.+?; * => nothing
	{\W*\bsomething *= *[^;]+?\W*} => nothing

#### For TGM format:
	^\W+\bsomething *= *.+?;\n => nothing
	{\W*\bsomething *= *[^;]+?\W*} => nothing

---

### Code

More to come, maybe, if anyone remembers this exists