**Welcome to the `akten` wiki!**

`akten` is most certainly a work-in-progress, and is nowhere near ready for use. It is still (pretty much) in the design stage.

However, the desired features of `akten` will be described below.
<br>

##### `akten tex`
This is a tool for building (La)TeX files tidily by placing all the `.aux`, `.log`, `.toc`, ... files in a subdirectory called `.temp/` (by default).

The stated usage is as follows:
```
        akten-tex [options] [<.tex file>]

latex                    Compile to PDF as LaTeX source (default)
t, tex                   Compile to PDF as TeX source
o=, output-dir=          Set output directory (defaults to .temp)
```

To explain how it is used, we will imagine the following directory tree:
```
school
└── work
    └── en
        ├── 0211#exposure.tex
        └── img
            └── 0211#owen.jpg
```
First we'll `cd` into `en/`.
```
$  cd ~/school/work/en
```
Then we'll build the `.tex` file.
```
$  akten tex 0211#exposure.tex
```
This produces the following result:
```
school
└── work
    └── en
        ├── 0211#exposure.tex
        ├── 0211#exposure.pdf
        ├── img
        │   └── 0211#owen.jpg
        └── .temp
             ├── 0211#exposure.aux
             ├── 0211#exposure.log
             ├── 0211#exposure.nav
             ├── 0211#exposure.out
             ├── 0211#exposure.snm
             └── 0211#exposure.toc
```
This prevents the visible directory from being cluttered up with all the helper files that `pdflatex` creates, without actually getting rid of them.

Want to build with `pdftex` instead of `pdflatex`? No problem.
```
$  akten tex --tex 0211#exposure.tex
```
or
```
$  akten tex -t 0211#exposure.tex
```

Want the helper files to go to a directory with a different name? Easy.
```
$  akten tex --output-dir .temp2 0211#exposure.tex
```
or
```
$  akten tex -o .temp2 0211#exposure.tex
```