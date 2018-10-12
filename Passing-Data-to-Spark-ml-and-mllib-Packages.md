The purpose of ikodaSparse is 

1. to ease the process of cleaning, manipulating and modifying data before machine learning algorithms are applied 

and also ...

2.  to ensure that meaningful text is mapped to labels/targets and columns/features to allow for meaningful presentation of results once analysis is complete.

ikodaSparse holds data in `org.apache.spark.ml.feature.LabeledPoint` format. <br>
It converts data into `org.apache.spark.mllib.regression.LabeledPoint` format and also into a `DataFrame`. <br>
Hence ikodaSparse is compatible with all versions of Spark's machine learning algorithms.

Assuming that;
 
    val myData:RDDLabeledPoint = RDDLabeledPoint.loadLibSvm
                                                 ("/pathtodata/data.libsvm")

The following code runs an older version of the Latent Dirichlet Allocation algorithm that requires an RDD of `org.apache.spark.mllib.regression.LabeledPoint`:
          
          val data:RDD[org.apache.spark.mllib.regression.LabeledPoint] = myData.convertToMLLibPackageRDD()
          val splits = data.randomSplit(Array(proportion, 1 - proportion))
          val (trainingData, testData) = (splits(0), splits(1))
          val mappedRDD: RDD[(Long, org.apache.spark.mllib.linalg.Vector)] = trainingData.zipWithIndex()
                                                                             .map {case (row, idx) =>new Tuple2
                                                                             (idx, row.features.toSparse)}
          val lda = new LDA()
          lda.setOptimizer("online")
          val model: LDAModel = lda.setK(topicCount).run(mappedRDD)

The following utilizes a DataFrame to pass data to the Spark 2.3.2 version of k-means analysis:

      val dfIn=myData.transformRDDToDataFrame()
      val kmeans = new org.apache.spark.ml.clustering.KMeans()
        .setK(numClusters)
        .setFeaturesCol("features")
        .setMaxIter(iterations)
        .setInitMode("k-means||")
        .setInitSteps(initSteps)
        .setSeed(1L)
      val model = kmeans.fit(dfIn)