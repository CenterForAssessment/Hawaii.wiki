Data analysis is conducted using the [R Software Environment](http://www.r-project.org/) in conjunction with the [SGP Package](http://centerforassessment.github.io/SGP/). Broadly, the analysis takes place in 6 steps.

1. prepareSGP
2. analyzeSGP
3. combineSGP
4. summarizeSGP
5. visualizeSGP
6. outputSGP

Because these steps are almost always conducted simultaneously, the [SGP Package](http://centerforassessment.github.io/SGP/) has wrapper functions ```abcSGP``` and ```updateSGP``` that "wrap" the above 6 steps into a single function call and simplify the source code associated with the analysis.

For the 2013 Hawaii analyses, we are updating analyses from the previous years and use the ```updateSGP``` function. The source code below 


```R
###########################################################
###
### Hawaii SGP Analysis for 2013
###
###########################################################

### Load SGP Package

require(SGP)


### Load previous SGP object and 2013 data

load("Data/Hawaii_SGP.Rdata")
load("Data/Hawaii_Data_LONG_2013.Rdata")


### Update SGPs

Hawaii_SGP <- updateSGP(
			what_sgp_object=Hawaii_SGP,
			with_sgp_data_LONG=Hawaii_Data_LONG_2013,
			sgPlot.demo.report=TRUE,
			parallel.config=list(BACKEND="PARALLEL", WORKERS=list(PERCENTILES=4, BASELINE_PERCENTILES=4, PROJECTIONS=4, LAGGED_PROJECTIONS=4, SUMMARY=4, GA_PLOTS=4, SG_PLOTS=1)))


### Save results

save(Hawaii_SGP, file="Data/Hawaii_SGP.Rdata")
```