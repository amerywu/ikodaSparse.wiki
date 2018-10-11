There is a range of data manipulation functions (see api for details). Here we present some of the more commonly used functions:

### Removing columns

        val idxToRemoveSet:Set[Int]= Set(23,432,679)
        val myNewData:Option[RDDLabeledPoint] = RDDLabeledPoint.removeColumnsDistributed(sparse0,idxSet))