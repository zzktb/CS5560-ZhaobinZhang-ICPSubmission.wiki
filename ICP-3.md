## All code and materials can be found in the following link [https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/tree/master/ICP-3](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/tree/master/ICP-3)

## Data: Abstraction on lung cancer

The dataset (inputs) used in this ICP is 5 abstractions from lung cancer-related papers. A screenshot is shown below to provide a quick view of the content of the data.

![inputs](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-3/images/inputs.png?raw=true)

## Triplets Extraction: SparkOpenIE.scala

Several modifications need to be made before running the code. 

1. change `val input` with `my_inputs.txt`, this is the inputs and each sentence will be analyzed to extract triplets.

2. Comment the `println(CoreNLP.returnTriplets("The dog has a lifespan of upto 10-12 years."))` with `println(input.collect().mkString("\n"))`, thus will show the results. 

A figure below shows the modifications made in the code. 

![code](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-3/images/spark_open_ie_code.png?raw=true)

The results are illustrated below. In each brackets, there are three elements separated by comma and followed by a confidence number.
![results](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-3/images/results_1of2.png?raw=true)

## Synoymns Extraction: WordNetSpark.scala

Several changes need to be made before executation. A figure is attached to show the changes.

![code](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-3/images/word_net_spark_code.png?raw=true)

The results show the synoymns for each word in the inputs as shown in the figure below.

![results](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-3/images/word_net_spark_results.png?raw=true)

## Summary

This ICP aims at extracting triplets and finding synoymns for each word in the inputs. SparkOpenIE.scala is used for triplets extraction which is the main structure of each sentence. WordNetSpark.scala is used for synoymns search which is semantic task. 