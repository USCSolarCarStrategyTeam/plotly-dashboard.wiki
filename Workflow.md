Adam is new to Strategy Team, and here is what he did for his first task on dashboard:
- Fork original USC/dashboard to Adam/dashboard;
- Clone to local environment to have Adams-macBook/dashboard with `remote` `origin` points to Adam/dashboard on GitHub;
- Add `remote` `upstream`, which points to USC/dashboard, to Adams-macBook/dashboard;
- Each time before development, `git fetch upstream` to get `upstream` updated with USC/dashboard;
- Merge `upstream/master` to `Adams-macBook/dashboard/master` and push updates to `Adam/dashboard`;

#### Now Adam had up-to-date Adam/dashboard Adams-macBook/dashboard

- When he develops, he:
  - Branch to new branch named `aBranchName` in Adams-macBook/dashboard;
  - Makes changes;
  - Merges into Adams-macBook/dashboard/<targetBranch> (in most cases, targetBranch is master, make sure <targetBranch> is up-to-date with USC/dashboard);
  - Goes to GitHub and manually create a pull request on USC/dashboard Pull request tab.
