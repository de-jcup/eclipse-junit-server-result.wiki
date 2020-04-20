# Eclipse JUnit server result

## About the plugin
Please read https://github.com/de-jcup/eclipse-junit-server-result/blob/master/README.md

## Examples
### Example 1
At next screenshot you see a very simple scenario: 

#### Import results were imported into view `JUnit server result`  

You can either
* import a folder containing children having multiple junit XML result files or 
* import single XML file(s) containing one ore multiple junit testsuites

You can do this by 
* drag files into the table area, or 
* opening the import wizard. *Import wizard will always remember last import location so you can easily reload interesting for local build results (e.g. gradle))*

#### Filter wanted test suites
The name filter was used, so only testsuites matching to `*example1` are listed. 

#### Select by doubleclick  
The found test suite was doubleclicked and so console and JUnit view have been opened to show the output/results

![Screenshot at 2020-04-18 18-37-56](https://user-images.githubusercontent.com/11644753/79669779-55b64780-81be-11ea-9ce5-63181bf16dd3.png)