The leops.el file should get symlinked to
   ~/.emacs.d/auctex/style/leops.el
The leops.cls file should get symlinked to
  TEXMFHOME/tex/latex/leops/leops.cls
where TEXMFHOME is whatever is returned from
  kpsewhich -var-value=TEXMFHOME
On my mac, this is /Users/leo/Library/texmf

Building
--------
The class source is leops.dtx; leops.cls is generated from it, so
edit leops.dtx (not leops.cls) and then regenerate the class with
  tex leops.ins

To build the documentation, leops.pdf:
  pdflatex leops.dtx
  makeindex -s gind.ist leops.idx
  makeindex -s gglo.ist -o leops.gls leops.glo
  pdflatex leops.dtx
  pdflatex leops.dtx
The -s style options are required: the doc package writes its index
entries with its own special characters, and plain "makeindex leops"
(which is what AUCTeX's Index command runs) garbles the index.  The
second makeindex builds the change history.
