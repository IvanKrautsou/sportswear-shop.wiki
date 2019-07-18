Developer starts working on the issue and moves from **_"To do"_** it to the column **_"In progress"_** . Developer creates the feature branch with respect to the naming conventions if feature branch is not yet created.

Set value original estimate if it was not yet set. 

While working with issue developer updates worklog daily.

Developer finishes the issue, he moves it to the **_"To review"_**, and assignes it to CTO, creates PR, adds CTO to the "reviewers" of this request.

CTO does review and accepts (Accept button in github) pull request if everything is fine. Otherwise ticket goes back to the **_"To do"_** column. A small comment is added on GitHub to notice the ticket moved back to **_"To do"_**. 

When CTO accepts the changes, ticket should be moved to the **_"Done"_** column, and code is merged to the `master` branch.