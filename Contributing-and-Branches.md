Members of The Procrastinators team have collaboration rights. We follow the below version control system:

# Issue Tracking for Project Management
Work is done through assigning team members to issues, that can be either Issues (non-code related items) or UserStories (code-related items). The assigned member should take ownership of the issue they are assigned to, and either complete the issue, or pass the assignee-ownership to other members after contributing. 
- Projects track the current Sprint, and the current status of Issues (either To-Do, In-Progress, or Done). 
- A numeric label, "Story Points", gives an estimate of the time complexity of a given issue. Issues should always be labeled with one of these. 
- Pull Requests (PRs) should also be managed by an assignee, who adds members of their sub-team to review their code as Reviewers. Remember to copy a link to the PR and message those who you want an opinion or a review from so that they are aware of your work!

# Branches
Work is separated into separate branches accordingly:  

## Master (master) branch
Requires at least 3 reviewers to merge into. This is for version releases, and is updated only when FE and BE agree and merge their respective developer branches

## Frontend Developer (developer/FE) Branch
Requires at least 1 reviewer (should be from the Frontend team) to merge into. This is the agreed upon FE developer code, and may work independently of the BE developer branch

## Backend Developer (developer/BE) Branch
Requires at least 1 reviewer (should be from the Backend team) to merge into. This is the agreed upon BE developer code, and may work independently of the FE developer branch

## Feature (/feature/{userStoryID#}) Branch
The work associated with a user story should at first be uniquely tied to a feature branch containing its ID number. This makes it much easier to tie PRs to a feature 

## Project Boards
These pages include a pleasing interface for categorizing issues into columns according to Sprints. An example is illustrated below

