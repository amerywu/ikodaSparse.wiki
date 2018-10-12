It should be stressed that ikodaSparse is not intended for advanced matrix computation. However, it is possible to run some simple computations, typically in order to clean or normalize data prior to implementing more advanced machine learning methods with Spark.

### An Example Computation
The following returns a row sum for each row in the data.

       val rowSumsMap: HashMap[Double, CellTuple] = RDDLabeledPoint.rowSums(myData)

The resulting row sums are passed into RDDLabeledPoint to run a computation on each active cell. 

       val _dividedBy: FTDoubleDouble_Double =
       {
           _ / _.toDouble
       }

       val myDataComputed::Option[RDDLabeledPoint]=RDDLabeledPoint.rowCellOnRowConstant
                                                                  ( myData, _dividedBy, rowSumsMap)

In the above case, each active cell value is divided by the row sum for the given row.

Perform column operations in the same way:

      val colSumsMap: Map[Int, CellTuple] = RDDLabeledPoint.colSums(myData)

      val myDataComputed::Option[RDDLabeledPoint]=RDDLabeledPoint.columnCellOnColumnConstant( myData,sparseNormalizeStep1._dividedBy, colSumsMap)

### Term Frequency - Inverse Document Frequency (TF-IDF)

TF-IDF is a common preliminary step before conducting k means analysis. This process is completed in two steps.

      val myDataTf = RDDLabeledPoint.termFrequencyNormalization(myData)
      val myDataTfIdf:Option[RDDLabeledPoint]=RDDLabeledPoint.inverseDocumentFrequency(myDataTf)

### Other Convenience Methods

`colStDevs `returns the standard deviation for the active cells of each column.

      val colSumsMap: Map[Double, CellTuple] = RDDLabeledPoint.colStDevs(myData)

`colMedian` returns the median value for the active cells of a column.

      val colSumsMap: Map[Double, CellTuple] = RDDLabeledPoint.colMedian(myData)