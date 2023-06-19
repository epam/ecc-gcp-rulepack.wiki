# Git workflow for rules creation

---
## Table of Contents
1. [Git branching strategy](#Git-branching-strategy)
2. [Git workflow for rules creation](#Git-workflow-for-rules-creation)

---

## Git branching strategy

![image](images/git-strategy.png)

1.  The main development is done in the **feature branches**.
    1.  One feature branch should contain one new rule.
    2.  Or you can use one feature branch, if you update a bunch of files at once, based on the same common characteristic
2.  **Features** are **merged to the develop** branch and deployed.
3.  **Develop** branch is **merged into the main** branch (after all tests in GitLab CI/CD pipeline have successfully passed).
4.  In case of a **change/hotfix** is required for the production version, a fix/hotfix branch is created from the main branch and merged back after the bug is fixed.  
    The fix is promoted downstream to develop and feature branches.

## Git workflow for rules creation

When you have a Jira ticket assigned for you to create a new rule, you should follow the next steps:

1.  **Clone the repository** of your cloud stream and navigate to its folder.
    ```bash
    git clone https://github.com/epam/ecc-gcp-rulepack.git
    cd ecc-gcp-rulepack
    ```
      
    
2.  **Checkout to a develop** branch, and from this branch **create a new** one for a new rule.  
    The new branch should have the following name format: **<ticket_number>/<rule_name>.**  
    For instance, let's take a ticket **ticket**, a new branch should be created like this:
    ```bash
    git switch develop
    git switch -c "3232/ecc-gcp-383-route-has-network-tag"
    ```
      
    
3.  Now you can start working on a rule.
    
    a.  Create a file **<policy_name>.yml** for future rule in **policies/** folder. How to name a file you can find here - [Rule file name convention](Rules-name-convention.md)
    b.  Create in **terraform/<policy_name>/**  green, **red**, and **iam** folders.
    c.  Create **placebo-green** and **placebo-red** folders in **tests/<policy_name>/**.
    d.  Create _**<policy_number>**_**\-policy.json** file in **terraform/<policy_name>/iam/** with minimum required permissions for a user to run Custodian policy.
    e.  Create **red_policy_test.py** in **tests/<policy_name>/**.
    f.  (Optional) Create **green_policy_test.py** in **tests/<policy_name>/** in case rule requires it.

    ```bash
    policy_name=<policy_name>
    policy_number=<policy_index_number>
    
    touch policies/$policy_name.yml
    mkdir -p terraform/$policy_name/{green,red,iam}
    mkdir -p tests/$policy_name/{placebo-green,placebo-red}
    touch terraform/$policy_name/iam/$policy_number-policy.json
    touch tests/$policy_name/red_policy_test.py
    ```

    <details>
    <summary>Click here to expand for example...</summary>
    <br/>

    ```bash
    touch policies/ecc-gcp-383-route-has-network-tag.yml
    mkdir -p terraform/ecc-gcp-383-route-has-network-tag/{green,red,iam}
    mkdir -p tests/ecc-gcp-383-route-has-network-tag/{placebo-green,lacebo-red}
    touch terraform/ecc-gcp-383-route-has-network-tag/iam/383-policy.json
    touch tests/ecc-gcp-383-route-has-network-tag/red_policy_test.py
    ```
    </details>
          
4.  When you've finished with a rule, execute `git status` to check that all necessary files are ready, and you accidentally didn't edit unnecessary files.
5.  Now, you can **stage, commit and push** your changes.  
    The commit message should consist of the full ticket name enclosed in square brackets and phrase: "Added static policy, terraform and test for <rule_name>", eg. **<ticket_number><rule_name>**. This phrase can vary based on changes you've made.
    
    ```bash
    git add .
    git commit -m"<ticket_number<rule_name>"
    git push -u origin <ticket_number>/<rule_name>
    ```

    ---
    > :information_source: **Note**
    > To avoid merge conflicts, it's highly recommended before **pushing changes to a remote branch**, switch to a develop branch, pull changes, switch back to your working branch and merge develop into your branch.
    ```bash
    git switch develop
    git pull
    git switch <ticket_number>/<rule_name>
    git merge develop
    ```
    --- 
    
      
    
6.  Open Git repository in a Web-browser and **create a merge request into develop** branch.
    *   For title enter your branch name: **<ticket_number>/<rule_name>**.
    *   Select an **Assignee**. It must be someone from your cloud stream or if it isn't possible, assign a merge request (MR) to someone with a sufficient level of competence in your cloud.
    *   In **"Merge options",** check both box "Delete source branch when the merge request is accepted." and "Squash commits when the merge request is accepted.".
    *   Navigate to the **"Changes"** tab, to check your changes again that everything is correct.
    *   Click "Create merge request".
7.  :warning: After you have created MR, you should move your Jira ticket to "In review" state.

  
> :information_source: **Note** <br/>
> If you pushed a branch to a remote repository, but after sometime you do not need it anymore, delete it from there. Do not keep unnecessary branches in a remote repository, keep it only if you need it in the future.

> :warning: **warning** <br/>
> Under no circumstances should you commit and push secret keys, credentials, or any kind of secret information to a remote repository.