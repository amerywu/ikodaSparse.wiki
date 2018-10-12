### Mapping Data
A primary purpose of ikodaSparse is to map column names and text labels to sparse data.

Assuming that

      val myData:RDDLabeledPoint = RDDLabeledPoint.loadLibSvm("/pathtodata/data.libsvm")

Get a column name from a column index:

      val colName:String=myData.getColumnName(3)

Get a label/target name from a numeric label value

      val labelName:String=myData.getTargetName(9.0)

Conversely:

      val colIdx:Int=myData.getColumnIndex("myColName")
      val label:Double=myData.getTargetIndex("myLabel")

It is also possible to retrieve all columns as a Map and all labels as a Map (see api for details).

### Example Use:
This is useful when generating reports on data analysis. For example, when running a k-means analysis:

RDDLabeledPoint can convert the data to a Dataset for k-means analysis

      val dataForKmeansAnalysis:DataSet=myData.transformRDDToDataFrame()`

The analysis returns a model. The model is hard to understand. The data results only show that, say, features 25 and 12 had a high weight in cluster 1.  We still don't know what each column/feature represents.

      val kmeans = new org.apache.spark.ml.clustering.KMeans().setK(2)
      val model = kmeans.fit(dataForKmeansAnalysis)

The model results can be mapped to meaningful column/feature names:
    
    

      val results:Seq[String]=model.clusterCenters.toSeq.map{
      clusterCenter =>

        clusterCenter.toSparse.indices.map {
          colIdx =>
            s"${clusterCenter(colIdx)}\t $colIdx \t ${myData.getColumnName(colIdx)}\n"
        }.mkString("\n")

      println("Weight\t Index\t Name" + results.mkString("\n"))

This returns:

> Weight&nbsp;&nbsp;&nbsp;Index&nbsp;&nbsp;&nbsp;Name<br>
> 0.012&nbsp;&nbsp;&nbsp;25&nbsp;&nbsp;&nbsp;Maple<br>
> 0.010&nbsp;&nbsp;&nbsp;12&nbsp;&nbsp;&nbsp;Donut<br>
> &nbsp;<br>
> 0.009&nbsp;&nbsp;&nbsp;15&nbsp;&nbsp;&nbsp;Herb<br>
> 0.008&nbsp;&nbsp;&nbsp;21&nbsp;&nbsp;&nbsp;Tea<br>

Which is a lot more useful than knowing features 25 and 12 cluster together.