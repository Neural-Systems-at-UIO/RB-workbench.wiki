## harbour setup


We have a project on harbour called workbench. 
https://docker-registry.ebrains.eu/harbor/projects/99/repositories
It has two images 
* workbench-dev  
* workbench-prod 


for the development and production builds respectively. The dev is built automatically when pushes are made to the dev branch of the github, and the prod is automatically built from pushes to the main branch.