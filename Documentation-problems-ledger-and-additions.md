Note: pylint may have stuff to diagnose stuff missing in docstrings. 
Have a look there before looking elsewhere.

[Pylint reference](https://pylint.pycqa.org/en/latest/technical_reference/features.html)

[Pylint features](https://docs.pylint.org/en/1.6.0/features.html)


# Main problems
This is a place to collect observations on mistakes us humans make when writing docs. 

This is to serve as a guide to those janitors that might need to clean up docs, but also, hopefully, 
for use to find or write tools to diagnose (and possibly repair) these kinds of problems. 

* `md` single backquote instead of the correct `rst` double backquote, when quoting code objects
* `md` triple backquotes instead of the correct `rst` `  .. code-block ::`
* Not skipping a line before a doctest block
* Not skipping a line after a doctest block
* copyright: it says ©NO COPYRIGHT, also needs the date of generation
* Missing argument or return description (perhaps better have nothing than an empty "Return-" or arg name without description?

![image](https://user-images.githubusercontent.com/1906276/146278145-6062bcd6-7552-448c-b1a0-4172266655d2.png)



# Nice to haves

* include bi-directional from and to doc and GitHub pages (minimal readme is already included in cfg file)
* regenerate: how to do it? manually removing docs?
* inject external content: for example readme.md in the root