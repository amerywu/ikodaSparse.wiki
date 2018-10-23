There are a range of data manipulation functions (see api for details). Here we present some of the more commonly used functions:



### Removing columns
Assuming that

        val myData:RDDLabeledPoint = RDDLabeledPoint.loadLibSvm
                                                     ("/pathtodata/data.libsvm")

There are two removeColumns methods. `removeColumnsDistributed` removes the columns from an RDD[LabeledPoint] on Spark executors (i.e., the process is distributed).

        val idxToRemoveSet:Set[Int]= Set(23,432,679)
        val myNewData:Option[RDDLabeledPoint] = RDDLabeledPoint.removeColumnsDistributed
                                                                (myData,idxSet))

`removeColumns` collects the data to the Spark driver and then removes the columns. 

        val idxToRemoveSet:Set[Int]= Set(23,432,679)
        val myNewData:Option[RDDLabeledPoint] = RDDLabeledPoint.removeColumns(
                                                                 myData,idxSet))

In both functions, column indices are not re-aligned. If we remove column 7, then the data will have columns 5,6,8,9.

`removeColumnsDistributed` also has a Boolean input parameter `failOnError`. If true, the function will fail (returning None) if a column flagged for removal does not exist in the dataset.

### Re-aligning Indices.
Re-align column indices sequentially as follows:

      val myNewData:Option[RDDLabeledPoint]=RDDLabeledPoint.resetColumnIndices(myData)

### Removing Rows
Remove all rows for specific categories as follows:

      val labelsToRemove:Seq[Double]=Seq(12.0,45.0)
      val myNewData:Option[RDDLabeledPoint]=RDDLabeledPoint.removeRowsByLabels
                                                            (myData,labelsToRemove)

Removing all duplicates:
      
      val myNewData:Option[RDDLabeledPoint]=RDDLabeledPoint.removeDuplicateRows(myData)

### Manipulating Labels/Targets
Two targets can be merged (perhaps because they have similar statistical properties).

      val myNewData:Option[RDDLabeledPoint]=RDDLabeledPoint.mergeTarget(myData,3.0, 6.0)

The label passed in as the second argument will changes to the label passed in as the third argument. Hence, in this case, all 3.0 labels become 6.0

Merge all targets except one, creating a dataset with two targets, the focus target and OTHER.

      val myNewData:Option[RDDLabeledPoint]=RDDLabeledPoint.dichotomizeTargetOrOther
                                                            (myData,3.0, myData.getTargetName(3.0))

In some datasets, one category can be highly over-represented (i.e., one category has 100000 rows but another just 5000). For some analyses, you may want to even the proportion of rows per label/target so that all targets are more equally represented. 

      val myNewData:Option[RDDLabeledPoint]=RDDLabeledPoint.evenProportionPerTarget(myData)

This method randomly removes rows assigned to a given label if the count of rows assigned to that label is greater than the median row count per label. 

### Row Identifiers
Typically, sparse data does not have a unique identifier for each row. 

RDDLabeledPoint keeps a UUID with each row. While this increases the memory footprint, the benefits are manifold. For example, the sparse data may have originated from a database. In this case,  the row id may be  set as the primary key or compound primary key from the data source. This allows for much more detailed checking of results when running data analyses. The source data is fully traceable. Hence:

       val dataWithRowIdsRDD[(LabeledPoint,Int,String)] = myData.sparseData

provides each LabeledPoint with a row id. The Int parameter is a hashcode generated from the LabeledPoint. If the label/target, features/columns and values are identical for two rows, the hashcode will be identical..



        