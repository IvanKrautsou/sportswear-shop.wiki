Developer starts working on the issue and moves from "TO DO" it to the column "IN PROGRESS" . Developer creates the feature branch with respect to the naming conventions if feature branch is not yet created.

Set value original estimate if it was not yet set. 

While working with issue developer updates worklog daily.

Developer finishes the issue, a merge is performed with the development branch, to include last modifications in feature branch. Afterwards he moves it to the "TO REVIEW" column and adds 1 other dev teammate to the "reviewers" of this request.

Dev teammate does review and accepts (Accept button in github) pull request if everything is fine. Otherwise ticket goes back to the "TO DO" column. A small comment is added on GitHub to notice the ticket moved back to TODO. 

When dev teammate accepts the changes, ticket should be moved to the "Done" column, and code is merged to the development branch.