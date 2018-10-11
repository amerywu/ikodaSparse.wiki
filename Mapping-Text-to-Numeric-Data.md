A primary purpose of ikodaSparse is to map column names and text labels to sparse data.

Assuming that
`val myData:RDDLabeledPoint = RDDLabeledPoint.loadLibSvm("/pathtodata/data.libsvm")`

To get a column name from a column index:
`val colName:String=myData.getColumnName(3)`
to get a label/target name from a numeric label value
`val labelName:String=myData.getTargetName(9.0)`


