- [Labels and Crossreferences](#Labels and Crossreferences)

## Labels and cross references

Defined labels:
* \label{subSection:${variable.name}}
* \label{tableVariable:${variable.name}}
* \label{tableQuestion:${variable.name}}
* \label{tableStatistics:${variable.name}}
* \label{tableValues:${variable.name}}
* \label{boxPlot:${variable.name}}
* \label{histogram:${variable.name}}

Example: 
${variable.name} will be replaced by Freemarker with 'testProject_AnyIds'

The labels are:

* \label{subSection:testProject_AnyIds}
* \label{tableVariable:testProject_AnyIds}
* ...


The correct ref call for the references are:
* \ref{subSection:testProject_AnyIds}
* \ref{tableVariable:testProject_AnyIds}
* ...


Important notice:

Special signs like the underscore will not be escaped within the labels! A support for this sign is given by the underscore package.