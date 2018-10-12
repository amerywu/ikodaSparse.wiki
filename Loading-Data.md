ikodaSparse data is stored in file systems as three separate files. (Note, however, that these files are opened with one method call). 

The files are:

*A libsvm file:*

> 42.0 12:1.0 78:2.0 258:1.0 275:1.0 302:1.0 348:1.0 362:1.0 492:1.0 494:1.0 642:1.0 1325:1.0 1583:1.0 2376:1.0 2501:1.0<br> 
> 42.0 151:1.0 415:1.0 907:1.0 9626:1.0<br>
> 4.0 48:1.0 211:1.0 881:1.0 6957:1.0 12667:1.0 15066:1.0

*A column/feature map:*

> 1,v_create<br>
> 2,scenario<br>
> 3,v_stimulate<br>
> 4,v_extract<br>

In this case, the first column/feature, represented by 1 in the libsvm file, is the verb "create"

*A label/target/category map:*

> life sciences,42.0<br>
> nursing,4.0<br>
> business,16.0<br>

**Naming conventions are important:**

On Hadoop, the three data sources must have the same file name and must use the following suffixes e.g., `mydata`, `mydata-columnMap` and `mydata-targetMap`

When opened from a local file system, the data must also include Windows friendly suffixes `.libsvm` for the sparseData and `.txt` for the two maps. e.g., `mydata.libsvm`, `mydata-columnMap.txt` and `mydata-targetMap.txt`


## Examples:
### Loading from local file system:
      
      val tryToOpen:Try[RDDLabeledPoint]=RDDLabeledPoint.loadLibSvmLocal( "./unitTestInput/mydata.libsvm")
      val sparse2:RDDLabeledPoint=tryToOpen.isSuccess match
      {
         case true=> tryToOpen.get
         case false => ....
      }

### Loading from Hadoop:

      val tryToOpen:Try[RDDLabeledPoint]=RDDLabeledPoint.loadLibSvm( "mydata", "hdfs://myHadoopPath")
      tryToOpen.isSuccess match
        {
            case true => Some(tryToOpen.get)
            case _ => .....
        }

### Loading from another source:
You may have loaded data from a database or other source. This can be passed to RDDLabeledPoint as a `DataSet `of `org.apache.spark.ml.feature.LabeledPoint` and two Maps, one for columns heads and one for label names.


       val tryToLoad:Try[RDDLabeledPoint] = RDDLabeledPoint.loadLibSvmFromHelper
                                                (labeledPointDs, columnsMap, targetMap, name)
       tryToLoad.isSuccess match
       {
          case true => Some(tryToLoad.get)
          case false=> None
       }

### Naming Data Sources
The `name `parameter in `loadLibSvmFromHelper` simply provides an identifier for the data source (perhaps denoting the data's origin). All `RDDLabeledPoint instances `can also be named with the `setName `method

### Validation
All three of the above load methods include an optional argument that enforces validation. If the number of columns in the column map does not match the number of columns in the libsvm data, then the load function will fail.

e.g., `RDDLabeledPoint.loadLibSvm( "mydata", "hdfs://myHadoopPath", true)`

### Warning
The indices in every row of the libsvm must be in strictly ascending order or the load will fail.