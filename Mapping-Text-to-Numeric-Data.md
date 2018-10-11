### Mapping Data
A primary purpose of ikodaSparse is to map column names and text labels to sparse data.

Assuming that<br>
&nbsp;&nbsp; `val myData:RDDLabeledPoint = RDDLabeledPoint.loadLibSvm("/pathtodata/data.libsvm")`

Get a column name from a column index:<br>
&nbsp;&nbsp;`val colName:String=myData.getColumnName(3)`<br>

Get a label/target name from a numeric label value<br>
&nbsp;&nbsp;`val labelName:String=myData.getTargetName(9.0)`<br>

Conversely:<br>
&nbsp;&nbsp;`val colIdx:Int=myData.getColumnIndex("myColName")`<br>
&nbsp;&nbsp;`val label:Double=myData.getTargetIndiex("myLabel")`

It is also possible to retrieve all columns as a Map and all labels as a Map (see api for details).

### Example Use:
This is useful when generating reports on data analysis. For example, when running a k-means analysis:

RDDLabeledPoint can convert the data to a Dataset for k-means analysis

&nbsp;&nbsp;`val dataForKmeansAnalysis:DataSet=myData.transformRDDToDataFrame()`

The analysis returns a model. The model is hard to understand unless we know what each column/feature represents.

&nbsp;&nbsp;`val kmeans = new org.apache.spark.ml.clustering.KMeans().setK(numClusters)`<br>
&nbsp;&nbsp;`val model = kmeans.fit(dfIn).fit(dfIn)`

The model results can be mapped to meaningful column/feature names:
    
    

      val results:Seq[String]=model.clusterCenters.toSeq.map{
      clusterCenter =>

        clusterCenter.toSparse.indices.map {
          colIdx =>
            s"${clusterCenter(colIdx)}\t $colIdx \t ${myData.getColumnName(colIdx)}\n"
        }.mkString("\n")

      println("Weight\t Index\t Name" + results.mkString("\n"))

This returns:

> Weight   Index   Name<br>
> 0.012    5       Maple<br>
> 0.010    12      Donut<br>
> &nbsp;<br>
> 0.009    15      Herb<br>
> 0.008    21      Tea<br>

Which is a lot more useful than knowing features 5 and 12 cluster together.