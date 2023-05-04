The objective of this space is to lay down a clear plan for decoupling the play store from the container application.

# Advantages
1. Offload the maintenance overhead
2. Avoid collision 
3. Create more modular components

# Idea
![image](https://user-images.githubusercontent.com/7145967/236110718-1c0fbc8d-a0ef-42cb-b99a-51ae8c7fa0bf.png)

# Explanation
The whole idea is revolving around the micro frontend. The microfrontend is a type of architecture where a web application is divided into different modules or individual functions, implemented autonomously, allowing frontend teams the same level of flexibility and speed that microservices provide to backend teams. 
The main application will be served as is however the plays will be hosted separately and when a  play is being requested by the container app, it will be served through module federation (or any other mechanism for microfront end)
An **important point** to note here is, we will not be creating an individual app for each play, rather a group of play would be identified automatically and provide an identity. The same identity needs to be informed to the container app to create an appropriate route table

# Workflow
1. Each play will be having its own package.json
2. A play will be assigned to a group automatically when merged
3. These groups need to be built separately 
4. All package.json files will be merged at the group level
5. Route table in the container app needs to be updated accordingly

#Backward compatibility
The major housekeeping job involved here is to translate existing plays to this new proposal. However, I guess there is no other option than bite the bullet

# Local Testing
TODO...