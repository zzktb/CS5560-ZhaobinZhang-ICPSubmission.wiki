## Use Spark program to perform statistics on 10 abstracts. [[Source]](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/tree/master/ICP-4)
### a. Word Count Statistics
The basic idea is to specify the input folder which contains all the abstract files you're gonna process. Use `sc.wholeTextFiles` to read the data, `flatMap` to split the inputs into word and `.map(word=>(word,1)` to calculate the word counts. Finally use `reduceByKey(_+_)` to sum the number of occurrences for the same key (word). The figure below illustrates the key points abovementioned. 

![wordcount_1](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-4/documents/wordcount_1.png?raw=true)

The results are shown in the figure below.

![wordcount_2](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-4/documents/wordcount_2.png?raw=true)

### b and c. Parts of Speech Statistics & WordNet Statistics
Almost follow the same pipeline as the above question. The only difference is by involving WordNet to get the synonyms and POS. The key points to run the code are marked in red rectangles as illustrated below.

![getpos_1](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-4/documents/get_pos_1.png?raw=true)

The results of POS statistics are illustrated in the figure below.

![getpos_2](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-4/documents/get_pos_2.png?raw=true)

The results of synonyms are shown below.

![getpos_3](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-4/documents/get_pos_3.png?raw=true)

### d. Medical Words Statistics
Before executing code, need to specify the input arguments, i.e., bioconcept, inputfile and results format. The figure below shows the arguments need to specified.

![medical_1](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-4/documents/medical_1.png?raw=true)


In the next code snippet, the section in red rectangle is to specify the input arguments. 

![medical_2](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-4/documents/medical_2.png?raw=true)

The results are shown in the next figure. 

![medical_3](https://github.com/zzktb/CS5560-ZhaobinZhang-ICPSubmission/blob/master/ICP-4/documents/medical_3.png?raw=true)

