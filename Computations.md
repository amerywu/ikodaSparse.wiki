It should be stressed that ikodaSparse is not intended for advanced matrix computation. However, it is possible to run some simple computations, typically in order to clean or normalize data prior to implementing more advanced machine learning methods with Spark.

### An Example Computation
The following returns a row sum for each row in the data.

       val rowSumsMap: HashMap[Double, CellTuple] = RDDLabeledPoint.rowSums(sparse)

The resulting row sums are passed into RDDLabeledPoint to run a computation on each active cell. 

       val _dividedBy: FTDoubleDouble_Double =
       {
           _ / _.toDouble
       }

       val sparseResult=RDDLabeledPoint.rowCellOnRowConstant( sparse, _dividedBy, rowSumsMap)

In the above case, each active cell value is divided by the row sum for the given row.

Perform column operations in the same way:

      val colSumsMap: Map[Int, CellTuple] = RDDLabeledPoint.colSums(sparse)

      RDDLabeledPoint.columnCellOnColumnConstant( sparse,sparseNormalizeStep1._dividedBy, colSumsMap)

