JaneDoe is new to Strategy Team, and here is what she did for his first task on dashboard:
- Fork original USC/dashboard to JaneDoe/dashboard;
- Clone to local environment to have JaneDoe-macBook/dashboard with `remote` `origin` points to JaneDoe/dashboard on GitHub;
- Add `remote` `upstream`, which points to USC/dashboard, to JaneDoe-macBook/dashboard;
- Each time before development, `git fetch upstream` to get `upstream` updated with USC/dashboard;
- Merge `upstream/master` to `JaneDoe-macBook/dashboard/master` and push updates to `JaneDoe/dashboard`;

#### Now JaneDoe had up-to-date JaneDoe/dashboard JaneDoe-macBook/dashboard

- When she develops, she:
  - Branch to new branch named `aBranchName` in JaneDoe-macBook/dashboard;
  - Makes changes in `aBranchName` branch;
  - Merge `aBranchName` branch into JaneDoe-macBook/dashboard/<targetBranch> (in most cases, targetBranch is `master` branch, make sure <targetBranch> is up-to-date with USC/dashboard);
  - Goes to GitHub and manually [create a pull request](https://github.com/USCSolarCarStrategyTeam/plotly-dashboard/pulls) on USC/dashboard Pull request tab (Google how to do that online). Since it is merge across the forks, so please click **cross the forks** to find the source branch `JaneDoe/dashboard/master`.
