# Overview
This page will provide some common rules which applied in:
- Branch
- Code & Commit Description
- Documents
- Email 

# Details
## Branch
- Branch name pattern: 
  + Main product branch: eR-Main
  + For backup version: eR-P-\<Version\> (which will be patched when the product is released) E.g. eR-P-1.0
  + For making feature: 
    * Front End: eR-D-FE\<feature code\>-\<feature name\>. E.g. eR-D-FE001-UserMgmt
    * Main Front End: eR-FrontEnd
    * Feature: eR-D-\<feature code\>-\<feature name\>. E.g. eR-D-001-UserMgmt
  + Fix fix issue: eR-E-\<issue code\> (\<small description\>). E.g. eR-E-4411

This is the example of committing code via branchs
![Git Workflow](https://drive.google.com/uc?export=view&id=127-XUrMcW_Nw9EqJokRVMucSQJncsoKp)

## Code & Commit Description 
- Commit description must contain prefix for features affected by these changes: 
  + General commit effects whole project: [Project] \<description\>
  + Normal commit: [\<feature name\>] \<description\>
  + Issue commit:  
    [\<feature name\>]  
    Issue: \<issue code\>  
    Root cause: \<reason\>  
    Solution: \<details\>  
    - E.g. 
       - [Project] Change package rules.
       - [Auth] Provide screen for checking authentication 
       - [User] Fix issue \#\<Number\>  
         Issue: the email address is incorrect.  
         Root cause: missing decryption progress in User list view.  
         Solution: apply decodeData() in SQL command.

- Package name: com.github.cimela.e.restaurant.\<feature\>.\<content\>  
  Some sample of common package name:
  + com.github.cimela.e.restaurant.user.controller
  + com.github.cimela.e.restaurant.user.service
  + com.github.cimela.e.restaurant.user.model