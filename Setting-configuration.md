## 1. Via Injections & from application.yml
See commit: https://github.com/mykasmod/springboot-configuration-basic/tree/c755f40e1e4b07722201c57b883b686363f9b249

**_Result:_**
> `configurationProjectProperties.projectName: Spring Boot` <br/>
> `setting project name: Spring Boot` <br/>
> `setting environment: Spring Boot` <br/>

## 2. Override jar configuration via **java -D** parameter
It's possible to overwrite configuration properties in command line by:
`java -Dconfiguration.projectName=SPRING -jar springboot-configuration-0.0.1-SAPSHOT.jar`

**_Result:_**
> `configurationProjectProperties.projectName: SPRING` <br/>
> `setting project name: SPRING` <br/>
> `setting environment: SPRING` 

## 3. Override jar configuration via application.properties file 
In the same location as jar file create application.properties and add:
`configuration.projectName=Spring and Spring Boot`

Run in command line:
`java -jar springboot-configuration-0.0.1-SAPSHOT.jar`

**_Result:_**
> `configurationProjectProperties.projectName: Spring and Spring Boot` <br/>
> `setting project name: Spring and Spring Boot` <br/>
> `setting environment: Spring and Spring Boot` <br/>

## 4. Override jar configuration via export
In command line:
> `export CONFIGURATION_PROJECTNAME=Spring`
> `java -jar springboot-configuration-0.0.1-SAPSHOT.jar`

**_Result:_**
> `configurationProjectProperties.projectName: Spring` <br/>
> `setting project name: Spring` <br/>
> `setting environment: Spring` <br/>
