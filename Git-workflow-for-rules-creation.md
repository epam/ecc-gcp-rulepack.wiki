
---

## Table of Contents
1. [:warning: Git branching strategy](#Git-branching-strategy)  
2. [:warning: Git workflow for rules creation](#Git-workflow-for-rules-creation) 
3. [Repository layout for static rules](#Repository-layout-for-static-rules)  

---

## Git branching strategy

![image](images/git-strategy.png)

1.  The main development is done in the **feature branches**.
    1.  One feature branch should contain one new rule.
    2.  Or you can use one feature branch, if you update a bunch of files at once, based on the same common characteristic
2.  **Features** are **merged into the main** branch (after all tests in Github CI/CD pipeline have successfully passed).

## Git workflow for rules creation

When you have a :warning: (Issue template) ticket assigned for you to create a new rule, you should follow the next steps:

1.  **Clone the repository** of the cloud stream and navigate to its folder.
    ```bash
    git clone https://github.com/epam/ecc-gcp-rulepack.git
    cd ecc-gcp-rulepack
    ```
      
    
2.  **Checkout to a main** branch, and from this branch **create a new** one for a new rule.  
    The new branch should have the following name format: :warning: **<ticket_number>/<rule_name>.**  
    For instance, let's take a ticket **ticket**, a new branch should be created like this:
    ```bash
    git switch main
    git switch -c "3232/ecc-gcp-010-no_api_keys_for_project"
    ```
      
    
3.  Now you can start working on a rule.  
    a.  Create a file **<policy_name>.yml** for future rule in **policies/** folder. How to name a file you can find here - [Rule file name convention](https://github.com/epam/ecc-gcp-rulepack/wiki/Rules-name-convention-gcp)  
    b.  Create in **terraform/<policy_name>/**  **green**, **red** folders.  
    c.  Create **placebo-green** and **placebo-red** folders in **tests/<policy_name>/**.   
    d.  Create **red_policy_test.py** in **tests/<policy_name>/**.  
    e.  (Optional) Create **green_policy_test.py** in **tests/<policy_name>/** in case rule requires it.

    ```bash
    policy_name=<policy_name>
    policy_number=<policy_index_number>
    
    touch policies/$policy_name.yml
    mkdir -p terraform/$policy_name/{green,red}
    mkdir -p tests/$policy_name/{placebo-green,placebo-red}
    touch tests/$policy_name/red_policy_test.py
    ```

    <details>
    <summary>Click here to expand for example...</summary>
    <br/>

    ```bash
    touch policies/ecc-gcp-010-no_api_keys_for_project.yml
    mkdir -p terraform/ecc-gcp-010-no_api_keys_for_project/{green,red}
    mkdir -p tests/ecc-gcp-010-no_api_keys_for_project/{placebo-green,lacebo-red}
    touch tests/ecc-gcp-010-no_api_keys_for_project/red_policy_test.py
    ```
    </details>
          
4.  When you've finished with a rule, execute `git status` to check that all necessary files are ready, and you accidentally didn't edit unnecessary files.
5.  Now, you can **stage, commit and push** your changes.  
    The commit message should consist of the full ticket name enclosed in square brackets and phrase: "Added static policy, terraform and test for <rule_name>", eg. **feature<rule_name>**. This phrase can vary based on changes you've made.
    
    ```bash
    git add .
    git commit -m"feature <rule_name>"
    git push -u origin feature/<rule_name>
    ```

    > :information_source: **Note**: 
    > To avoid merge conflicts, it's highly recommended before **pushing changes to a remote branch**, switch to a main branch, pull changes, switch back to your working branch and merge main into your branch.
    > ```bash
    > git switch main
    > git pull
    > git switch feature/<rule_name>
    > git merge main
    > ```
    
      
    
6.  Open Git repository in a Web-browser and **create a pull request into main** branch.
    *   For title enter your branch name: **feature/<rule_name>**.
    *   Select an **Assignee**. It must be someone from your cloud stream or if it isn't possible, assign a pull request (PR) to someone with a sufficient level of competence in your cloud.
    *   In **"Pull options",** check both box "Delete source branch when the pull request is accepted." and "Squash commits when the pull request is accepted.".
    *   Navigate to the **"Changes"** tab, to check your changes again that everything is correct.
    *   Click "Create pull request".
7.  :warning: After you have created PR, you should move your ticket to "In review" state.

  
> :information_source: **Note**: 
> If you pushed a branch to a remote repository, but after sometime you do not need it anymore, delete it from there. Do not keep unnecessary branches in a remote repository, keep it only if you need it in the future.

> :warning: **Warning**: 
> Under no circumstances should you commit and push secret keys, credentials, or any kind of secret information to a remote repository.



## Repository layout for static rules

The layout represents a base folder and file structure for repositories with static rules. This structure may vary slightly from cloud to cloud, but in most cases, you need to adhere to it.

*   :warning: **_iam_** - contains terraform scripts to create a custom role with minimal permissions to run all Cloud Custodian rules in the repository.
*   **_policies_** - contains rules in _.yml_ format. Check our naming convention - [Rules name convention](https://github.com/epam/ecc-gcp-rulepack/wiki/Rules-name-convention-gcp).
*   **_terraform_** - contains terraform scripts for each rule in the repository. Check how to write terraform scripts - [Terraform - Guide](https://github.com/epam/ecc-gcp-rulepack/wiki/Terraform-Guide-GCP).
*   **_terraform/<rulename>/iam_** - contains JSON file with permissions for creating a custom role with minimal permissions that is able to run a specific Cloud Custodian rule in the repository (only for [AWS](https://github.com/epam/ecc-aws-rulepack) and [Azure](https://github.com/epam/ecc-azure-rulepack)).
*   **_tests_** - contains the python test file _red_policy_test.py_ and folders with records of green and red infrastructure in json files. In some rare cases, it may contain the _green_policy_test.py_ test file.
*   **_CHANGELOG.md_** and **_version_** - contains information about recent updates in the repository. It is updated once a week at the end of the sprint.

![image](images/repository_structure.png)