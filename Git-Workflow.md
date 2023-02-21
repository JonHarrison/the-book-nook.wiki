# The workflow adopted for this project is as follows

### 1. Develop on individual branches

* Development issues are implemented on a feature branch
* Bug fixes are implemented on a bugfix branch
* Prototype or experimental code (to investigate a concept or provide a code snippet for some aspect of the application) are implemented on a prototype branch
* Any other branches are generated as required but should follow the type/description structure

**Rules are setup to prevent pushes directly into the main or development branches ; changes can only be merged into these branches via a pull request which involves a review by another member of the team**

***

### 2. Merge into the development branch

When development on a branch is complete and ready to be merged a pull request (PR) is raised from the branch into the development branch. This can be reviewed and approved by anyone on the team.

When raising a PR remember to set yourself as Assignee, add relevant reviewers, set the project and milestone and ensure the PR is linked to the relevant issue which will be automatically closed once the PR is approved and merged

***

### 3. Once the milestone for the MVP has been reached publish

The development branch builds up until the criteria for a minimum viable product (MVP) are met. At this point a pull request for development > main will be raised and the project can be published on GitHub pages.

***

### 4. Continue development to the next milestone

Development can continue pulling branches into development until the next milestone is reached. At this point the current MVP in main can be tagged with a version label or pulled into a release/X.Y.Z branch and a new PR raised from development > main.

## Resources

https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html
https://www.notion.so/zarkom/Introduction-to-Git-ac396a0697704709a12b6a0e545db049
https://www.notion.so/zarkom/Introduction-to-GitHub-202af6f64bbd4299b15f238dcd09d2a7
https://youtube.com/watch?v=USjZcfj8yxE&feature=share
https://youtube.com/watch?v=nhNq2kIvi9s&feature=share
