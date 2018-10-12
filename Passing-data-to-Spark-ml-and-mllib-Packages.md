The purpose of ikodaSparse is to ease the process of cleaning, manipulating and modifying data before machine learning algorithms are applied 

and also

to ensure that meaningful text is mapped to labels/targets and columns/features to allow for meaningful presentation of results once analysis is complete.

ikodaSparse holds data in org.apache.spark.ml.feature.LabeledPoint format. It converts data into org.apache.spark.mllib.regression.LabeledPoint format and also into a DataFrame. Hence ikodaSparse is compatible with all versions of spark machine learning algorithms.

The following code runs an older version of the Latent Dirichlet Allocation algorithm that requires an RDD of mllib LabeledPoint 
          
          val data:RDD[org.apache.spark.mllib.regression.LabeledPoint] = myData.convertToMLLibPackageRDD()
          val splits = data.randomSplit(Array(proportion, 1 - proportion))
          val (trainingData, testData) = (splits(0), splits(1))
          val mappedRDD: RDD[(Long, org.apache.spark.mllib.linalg.Vector)] = trainingData.zipWithIndex()
                                                                             .map {case (row, idx) =>new Tuple2
                                                                             (idx, row.features.toSparse)}
          val lda = new LDA()
          lda.setOptimizer("online")
          val model: LDAModel = lda.setK(topicCount).run(mappedRDD)