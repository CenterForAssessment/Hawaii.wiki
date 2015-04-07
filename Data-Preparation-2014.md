### Data Preparation of 2014 HSA Data

#### Student level data preparation

In the source code below, the data supplied by the Hawaii Department of Education is a pipe delimited file named Hawaii_Data_LONG_2014.txt and is located in the relative folder 
Data/Base_Files. Following the text data being read into R, the data is cleaned up variable by variable to ensure that it matches previously established data naming conventions. 

```R
###########################################################################
###
### R Syntax for construction of 2014 Hawaii LONG data file
###
###########################################################################

### Load SGP Package

require(SGP)
require(data.table)

### Load tab delimited data

Hawaii_Data_LONG_2014 <- as.data.table(read.csv("Data/Base_Files/Hawaii_Data_LONG_2014.txt", sep="|", stringsAsFactors=FALSE))


### Tidy up data

setnames(Hawaii_Data_LONG_2014, c("Valid_Case", "year", "grade", "lastName", "firstName", "ELL.Status"), c("VALID_CASE", "Year", "Gr", "LName", "FName", "ELL_STATUS_MULTILEVEL"))
Hawaii_Data_LONG_2014$VALID_CASE <- "VALID_CASE"
Hawaii_Data_LONG_2014$Year <- as.character(Hawaii_Data_LONG_2014$Year)
Hawaii_Data_LONG_2014$Gr <- as.character(Hawaii_Data_LONG_2014$Gr)
Hawaii_Data_LONG_2014$IDNO <- as.character(Hawaii_Data_LONG_2014$IDNO)
Hawaii_Data_LONG_2014$DOE_Ethnic <- as.factor(Hawaii_Data_LONG_2014$DOE_Ethnic)
Hawaii_Data_LONG_2014$Fed7_Ethnic <- as.factor(Hawaii_Data_LONG_2014$Fed7_Ethnic)
Hawaii_Data_LONG_2014$Fed5_Ethnic <- as.factor(Hawaii_Data_LONG_2014$Fed5_Ethnic)
Hawaii_Data_LONG_2014$Disadv <- as.factor(Hawaii_Data_LONG_2014$Disadv)
Hawaii_Data_LONG_2014$ELL <- as.factor(Hawaii_Data_LONG_2014$ELL)
Hawaii_Data_LONG_2014$SpEd <- as.factor(Hawaii_Data_LONG_2014$SpEd)
Hawaii_Data_LONG_2014$Migrant <- as.factor(Hawaii_Data_LONG_2014$Migrant)
Hawaii_Data_LONG_2014$Scale_Score <- as.numeric(Hawaii_Data_LONG_2014$Scale_Score)
Hawaii_Data_LONG_2014$Proficiency_Level <- factor(Hawaii_Data_LONG_2014$Proficiency_Level, levels=c("Well Below Proficiency", "Approaches Proficiency", "Meets Proficiency", "Exceeds Proficiency"), ordered=TRUE)
Hawaii_Data_LONG_2014$FSY <- as.factor(Hawaii_Data_LONG_2014$FSY)
Hawaii_Data_LONG_2014$ETHNICITY <- as.character(Hawaii_Data_LONG_2014$Fed7_Ethnic)
Hawaii_Data_LONG_2014$ETHNICITY[Hawaii_Data_LONG_2014$DOE_Ethnic %in% c("Native Hawaiian", "Part-Hawaiian")] <- "Native Hawaiian"
Hawaii_Data_LONG_2014$ETHNICITY <- as.factor(Hawaii_Data_LONG_2014$ETHNICITY)
levels(Hawaii_Data_LONG_2014$ETHNICITY)[c(3,4)] <- c("Black or African American", "Hispanic or Latino")
Hawaii_Data_LONG_2014$District[Hawaii_Data_LONG_2014$District=="Charter"] <- "Charter Schools"
Hawaii_Data_LONG_2014$Complex <- as.factor(Hawaii_Data_LONG_2014$Complex)
levels(Hawaii_Data_LONG_2014$Complex) <- as.vector(sapply(levels(Hawaii_Data_LONG_2014$Complex), capwords))
levels(Hawaii_Data_LONG_2014$Complex)[c(21,24,38)] <- paste(levels(Hawaii_Data_LONG_2014$Complex)[c(21,24,38)], "Complex")
levels(Hawaii_Data_LONG_2014$Complex) <- as.vector(sapply(sapply(strsplit(sapply(levels(Hawaii_Data_LONG_2014$Complex), capwords), " "), head, -1), paste, collapse=" "))
levels(Hawaii_Data_LONG_2014$Complex)[29] <- "McKinley"
Hawaii_Data_LONG_2014$Complex.Area <- as.factor(Hawaii_Data_LONG_2014$Complex.Area)
levels(Hawaii_Data_LONG_2014$Complex.Area)[8] <- "Hilo-Laupahoehoe-Waiakea"

Hawaii_Data_LONG_2014$GENDER <- as.factor(Hawaii_Data_LONG_2014$GENDER)
Hawaii_Data_LONG_2014$ELL_STATUS_MULTILEVEL <- as.factor(Hawaii_Data_LONG_2014$ELL_STATUS_MULTILEVEL)
Hawaii_Data_LONG_2014$SCHOOL_NAME <- as.factor(Hawaii_Data_LONG_2014$SCHOOL_NAME)
Hawaii_Data_LONG_2014$DISTRICT_NAME <- as.factor(Hawaii_Data_LONG_2014$DISTRICT_NAME)
Hawaii_Data_LONG_2014$STATE_ENROLLMENT_STATUS <- as.factor(Hawaii_Data_LONG_2014$STATE_ENROLLMENT_STATUS)
Hawaii_Data_LONG_2014$SCHOOL_ENROLLMENT_STATUS <- as.factor(Hawaii_Data_LONG_2014$SCHOOL_ENROLLMENT_STATUS)
Hawaii_Data_LONG_2014$DISTRICT_ENROLLMENT_STATUS <- as.factor(Hawaii_Data_LONG_2014$DISTRICT_ENROLLMENT_STATUS)
Hawaii_Data_LONG_2014$COMPLEX_ENROLLMENT_STATUS <- as.factor(Hawaii_Data_LONG_2014$COMPLEX_ENROLLMENT_STATUS)
Hawaii_Data_LONG_2014$COMPLEX_AREA_ENROLLMENT_STATUS <- as.factor(Hawaii_Data_LONG_2014$COMPLEX_AREA_ENROLLMENT_STATUS)

Hawaii_Data_LONG_2014$FSY_SchCode[Hawaii_Data_LONG_2014$FSY_SchCode="NULL"] <- NA
Hawaii_Data_LONG_2014$FSY_SchCode <- as.integer(Hawaii_Data_LONG_2014$FSY_SchCode)

### Reorder variables

my.variable.order <- c("VALID_CASE", "Domain", "Year", "Gr", "IDNO", "LName", "FName", "SCode_Admin_Rollup", "School_Admin_Rollup", "FSY_SchCode", "EMH.Level", "DCode", "District", "CCode", "Complex",
	"CACode", "Complex.Area", "Sex", "ETHNICITY", "DOE_Ethnic", "Fed7_Ethnic", "Fed5_Ethnic", "Disadv", "ELL", "ELL_STATUS_MULTILEVEL", "SpEd", "Migrant", "Scale_Score", "Proficiency_Level", 
	"FSY", "SCHOOL_ENROLLMENT_STATUS", "DISTRICT_ENROLLMENT_STATUS", "COMPLEX_ENROLLMENT_STATUS", "COMPLEX_AREA_ENROLLMENT_STATUS", "STATE_ENROLLMENT_STATUS") 
setcolorder(Hawaii_Data_LONG_2014, my.variable.order)


### Save results

save(Hawaii_Data_LONG_2014, file="Data/Hawaii_Data_LONG_2014.Rdata")
```

Note that the naming conventions associated with Hawaii data provided by the DOE and the naming conventions used by the SGP Package are different. The
[SGP Package](http://www.sgp.io) accommodates different state data naming conventions through the use of a meta-data lookup table
embedded within the [SGPstateData](https://github.com/CenterForAssessment/SGPstateData) Rdata object in the package. The variable name lookup table for 
Hawaii is shown below with **names.provided** giving the state specific names, **names.sgp** the SGP Package specific names, **names.type** giving the type 
associated with the variable which is used within [```summarizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R) to construct 
group summaries, **names.info** providing meta-data associated with the variable, and **names.output** a Boolean indicator of whether variable should be used
with [```summarizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R).

|names.provided|names.sgp|names.type|names.info|names.output|
|--------------|---------|----------|----------|------------|
|Year|YEAR|time|Year (testing year) associated with record||
|IDNO|ID|individual|Unique student identifier||
|LName|LAST_NAME|label|Last name of student||
|FName|FIRST_NAME|label|First name of student||
|Gr|GRADE|institution_level|Grade level of test taken||
|Domain|CONTENT_AREA|content|Content area (Mathematics or Reading)||
|Scale_Score|SCALE_SCORE|measure|Student scale score||
|Proficiency_Level|ACHIEVEMENT_LEVEL|measure|Achievement level associated with student score||
|SCode_Admin_Rollup|SCHOOL_NUMBER|institution|School number rolled up for administration purposes possibly containing multiple SCHOOL_NUMBERs||
|School_Admin_Rollup|SCHOOL_NAME|label|School name rolled up for administration purposes possibly containing multiple SCHOOL_NUMBERs||
|GradeRange|GRADE_RANGE|institution_type|Grade range of school||
|SchlType|SCHOOL_TYPE|institution_type|Type of School (Charter/DOE/Special)||
|EMH.Level|EMH_LEVEL|institution_type|Elementary/Middle/High School designation||
|Type|SCHOOL_LEVEL|institution_type|Elementary/Elementary-Middle/Middle/Middle-High/High School designation||
|DCode|DISTRICT_NUMBER|institution|District number||
|District|DISTRICT_NAME|label|District name||
|CCode|COMPLEX_NUMBER|institution|Complex number||
|Complex|COMPLEX_NAME|label|Complex name||
|CACode|COMPLEX_AREA_NUMBER|institution|Complex area number||
|Complex.Area|COMPLEX_AREA_NAME|label|Complex area name||
|ETHNICITY|ETHNICITY|demographic|Student ethnicity combining FED7 and DOE for Native Hawaiian|TRUE|
|DOE_Ethnic|ETHNICITY_DOE|demographic|Student ethnicity using DOE categories|TRUE|
|Fed5_Ethnic|ETHNICITY_FED5|demographic|Student ethnicity using FED 5 categories|FALSE|
|Fed7_Ethnic|ETHNICITY_FED7|demographic|Student ethnicity using FED 7 categories|FALSE|
|Disadv|DISADVANTAGED_STATUS|demographic|Disadvantaged status|TRUE|
|ELL|ELL_STATUS|demographic|Student ELL status indicator|TRUE|
|ELL_STATUS_MULTILEVEL|ELL_STATUS_MULTILEVEL|demographic|Student ELL multi-level status indicator|TRUE|
|SpEd|SPECIAL_EDUCATION_STATUS|demographic|Student special education status indicator|TRUE|
|Sex|GENDER|demographic|Student gender|TRUE|
|Source|TEST_ADMINISTRATION|type of test|HSA/HSAA/HLIP/HAPA/Linapuni||
|Migrant|MIGRANT_STATUS|demographic|Student migrant status|TRUE|
|HIGH_NEED_STATUS|HIGH_NEED_STATUS|demographic|High need status flag|TRUE|
|HIGH_NEED_STATUS_DEMOGRAPHIC|HIGH_NEED_STATUS_DEMOGRAPHIC|demographic|High need status flag indicating ELL or SPED or DISADVANTAGED|TRUE|
|FSY|FULL_SCHOOL_YEAR_STATUS|demographic|Full school year status indicator|TRUE|
|SCHOOL_ENROLLMENT_STATUS|SCHOOL_ENROLLMENT_STATUS|institution_inclusion|School inclusion/accountability indicator||
|DISTRICT_ENROLLMENT_STATUS|DISTRICT_ENROLLMENT_STATUS|institution_inclusion|District inclusion/accountability indicator||
|COMPLEX_ENROLLMENT_STATUS|COMPLEX_ENROLLMENT_STATUS|institution_inclusion|Complex inclusion/accountability indicator||
|COMPLEX_AREA_ENROLLMENT_STATUS|COMPLEX_AREA_ENROLLMENT_STATUS|institution_inclusion|Complex Area inclusion/accountability indicator||
|STATE_ENROLLMENT_STATUS|STATE_ENROLLMENT_STATUS|institution_inclusion|State inclusion/accountability indicator||
|VALID_CASE|VALID_CASE|individual inclusion|Valid case indicator||

#### Student-Instructor link data preparation

In addition to preparation the student level file for analysis, Hawaii also utilizes the SGP package [SGP Package](www.sgp.io) for the summarization of instructor level data.
Utilization of this requires a student-instructor lookup file so that appropriate summary level variables can be created. In the source code below, student-instructor data provided
by the Hawaii Department of Education is read into R and cleaned for use in SGP analyses.

```R
################################################################################
###
### R Syntax for for the construction of the 2014 student-instructor lookup table
###
################################################################################

### Load SGP Package

require(SGP)
require(data.table)


###########################################################################
###
### Create teacher linkage file
###
###########################################################################

### Load data

Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER <- read.delim("Data/Base_Files/BFK_Cleaned_Spring_2014.txt")


### Extract relevant variables

variables.to.use <- c("StaffUniqueID", "StaffLastName", "StaffFirstName", "SchoolCode", "SchoolName", "SubjectName", "RosterStatus", "StateStudentID", "StudentGradeLevel", "Terms")
Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER <- as.data.table(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER[,variables.to.use])


### Tidy up data 

setnames(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER, 
	names(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER), 
	c("INSTRUCTOR_NUMBER", "INSTRUCTOR_LAST_NAME", "INSTRUCTOR_FIRST_NAME", "SCHOOL_NUMBER", "SCHOOL_NAME", "CONTENT_AREA", "ROSTER_STATUS", "ID", "GRADE", "TERMS"))
Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$YEAR <- "2014"
setcolorder(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER, c(8,6,11,1,2,3,4,5,7,9,10))

Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$ID <- as.character(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$ID)
Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$CONTENT_AREA <- as.character(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$CONTENT_AREA)
Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$CONTENT_AREA[Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$CONTENT_AREA=="Math"] <- "MATHEMATICS"
Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$CONTENT_AREA[Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$CONTENT_AREA=="Language Arts"] <- "READING"
Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$INSTRUCTOR_NUMBER <- as.character(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$INSTRUCTOR_NUMBER)
Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$INSTRUCTOR_ENROLLMENT_STATUS <- factor(1, levels=0:1, labels=c("Enrolled Instructor: No", "Enrolled Instructor: Yes"))

Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER <- subset(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER, ROSTER_STATUS %in% c("Submitted", "Approved"))

setkey(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER, ID, CONTENT_AREA, INSTRUCTOR_NUMBER)
Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER <- Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER[!duplicated(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER)]


### Create Weight Variable

Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER[,INSTRUCTOR_WEIGHT:=round(TERMS/sum(TERMS, na.rm=TRUE), digits=2), by=list(ID, CONTENT_AREA)]


### NULL out extraneous variables

Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$SCHOOL_NUMBER <- Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$SCHOOL_NAME <- Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$GRADE <- NULL
Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$TERMS <- Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER$ROSTER_STATUS <- NULL


### Set column order

tmp.column.order <- c('ID', 'CONTENT_AREA', 'YEAR', 'INSTRUCTOR_NUMBER', 'INSTRUCTOR_LAST_NAME', 'INSTRUCTOR_FIRST_NAME', 'INSTRUCTOR_WEIGHT', 'INSTRUCTOR_ENROLLMENT_STATUS')
setcolorder(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER, tmp.column.order)
setkeyv(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER, c("ID", "CONTENT_AREA", "YEAR"))


### Save results

save(Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER, file="Data/Hawaii_Data_LONG_2014_INSTRUCTOR_NUMBER.Rdata")
```
