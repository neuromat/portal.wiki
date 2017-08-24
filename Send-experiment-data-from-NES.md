# How to send experiment data from NES to the Neuromat Open database

## System configuration
A system configuration must to be performed before sending experiment data from NES to the Neuromat Open database, to do this update the settings.py file with the lines below:

## Portal API configuration
PORTAL_API = {
    'URL': '', 
    'PORT': '',
    'USER': '',
    'PASSWORD': ''
}

## Experiment configuration
To send experiment data from NES, each experiment must to be setting as public. This can be done in the experiment page, as is shown in the figure below. 


Also there are others information that will be relevant in the moment of evaluation of the experiment by the trustees:
1. Project info URL: if the url exists, in this field put the url of the project to which the experiment belongs .
1. URL of the project approved by the ethics committee: in this field, put the url that refers the ethics committee.
1. Project file approved by the ethics committee: 
1. Data acquisition is concluded: 

  

***

[[Back | home]]