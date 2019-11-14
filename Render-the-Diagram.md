Once you have generated the gv file you can produce diagrams in [a variety of formats](https://graphviz.gitlab.io/_pages/doc/info/output.html). Most common I suppose would be:
```cmd
dot -Tsvg uspGetBillOfMaterials.gv -o test.svg
or
dot -Tpng uspGetBillOfMaterials.gv -o test.png
or
dot -Tjpg uspGetBillOfMaterials.gv -o test.jpg
```
I'd recommend using the -o output option as redirection only works for svg files in my experience.

To give
![AdvWorks example](https://github.com/MichaelSScott/GraphDoc/blob/master/images/AWeg.png)

Granted, not the most complex example but that's that basic procedure for drawing procedures.