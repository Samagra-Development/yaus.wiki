#### A Beginner friendly guide for contributors  
Contributing to an open source project can be tough especially for beginners who are not so familiar with navigating the codebase. This guide hopefully will help all such contributors to find a way in which they can contribute to yaus.

Before getting starting out with contributing to an open source project it is always a good idea to spent some time understanding a high level overview of the parts with which it is made of, There is already an excellent description of [Yaus Architecture](https://github.com/Samagra-Development/yaus/wiki/Architecture) we will highly recommend you to check that out once it will help you later on to connect the dots.  

We will dividing this guide into two parts broadly 
1. Frontend 
2. Backend

Since contributors who want to contribute to frontend need not to have a thorough understanding of backend and vice-versa. You can directly skip to the parts thats relavant to you :)  

### Frontend
- Yaus frontend is primarily written in **react** with **ant-design** as a UI library. Even a basic understaning in any of these will be more than sufficient for you to get started with contributing to yaus. If not don't worry read till the end to explore others ways in which you can still contribute or upskill yourself to contribute to yaus.
- Yaus have two frontend one is an admin app and other is main yaus app. You can find the code for both of them in 
  apps --> admin
  apps --> frontend --> src
To run any of these frontend you just need to  run `nx serve <app_name>` for example to run yaus main frontend run `nx serve frontend`
PS: Yaus is a monorepo meaning the whole code resides in a single repo , this is especially helpful since it enables code-sharing and enhance developers productivity since both the frontend and backend code lies in the same repo. **NX** is a tool which we are using in yaus to help us build and manage this monorepo. You can read more about NX [here](https://nx.dev/) but for starting this much intro will also be sufficient since we will be having an overview of project structure anyways.  
Project structure
