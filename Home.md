### Welcome my cdk_nag wiki! 
Over the course of summer 2021, I worked on the cdk_nag project to add in CDK Aspects that check for NIST 800-53 compliance. This wiki contains pages with a brief overview on how I did it and how everything works.

### What is cdk_nag, and what does it do?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When ProServe Consultants develop applications for customers using the AWS Cloud Development Kit (CDK), they often use AWS Config conformance packs to ensure and maintain compliance with different industry standards. However, these conformance packs are only able to check for compliance and apply remediation efforts after the application is deployed and the resources have been provisioned. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In order to give consultants and developers earlier coverage and faster compliance, Secure Aspects works to check CDK code stacks before deployment. This summer, my team and I worked to turn the NIST 800-53 Config conformance pack rules into CDK aspects that do exactly that. On an individual level, my responsibility was to code all of the rules that deal with auditing and logging into our NIST 800-53 CDK aspect. 