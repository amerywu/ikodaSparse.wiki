It should be stressed that ikodaSparse is not intended for advanced matrix computation. However, it is possible to run some simple computations, typically in order to clean or normalize data prior to implementing more advanced machine learning methods with Spark.

### An Example Computation
The following returns a row sum for each row in the data.

       val rowSumsMap: HashMap[Double, CellTuple] = RDDLabeledPoint.rowSums(sparse)

The resulting row sums can then be passed into RDDLabeledPoint to run a computation on each active cell. 

       val _dividedBy: FTDoubleDouble_Double =
       {
           _ / _.toDouble
       }

       val sparseResult=getOrThrow(RDDLabeledPoint.rowCellOnRowConstant1( sparse, _dividedBy, rowSumsMap))

In the above case, each active cell value is divided by the row sum for the given row.

